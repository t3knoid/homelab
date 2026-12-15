---
title: "Securing a Public Homelab Service with Cloudflare and Nginx"
---

# Securing a Public Homelab Service with Cloudflare and Nginx

Dec 14, 2026

I wanted to put ROSIE, my self-hosted AI assistant, on the internet (see [Building ROSIE](building_rosie.md)). Not all of it. Just the public page. The admin side, uploads and settings stay at home on the LAN.

My sites already sit behind Cloudflare, so I figured most of the work was done. It wasn't. This is how I closed the gaps using Cloudflare's free plan and my frontend Nginx reverse proxy. It works for any service that needs a public page but should keep its admin functions to itself.

The examples use `app.refol.us` as the site name. Swap in your own site, paths and limits.

If you want to skip ahead, you can see the result yourself at [rosie.refol.us](https://rosie.refol.us). The full write-up of the setup starts below.

## The problem

A typical homelab site passes every request straight to the app. My server blocks allow only the LAN subnets and Cloudflare's IP ranges, then deny everything else. That stops anyone from going around Cloudflare. So far so good.

Here's the thing. Every internet visitor shows up at my proxy with a Cloudflare IP. To Nginx, "allow Cloudflare" means "allow the whole internet." I mean, that's the whole point of a proxy, right? That leaves two holes:

- **Anyone can reach the admin endpoints.** A lot of self-hosted apps expose upload, sync, settings or API docs pages with weak authentication or none at all.
- **Anyone can abuse the expensive endpoints.** A search, AI or report endpoint that chews through seconds of CPU or GPU per request can be tied up by a single script. ROSIE's AI endpoint is exactly that kind of endpoint.

There's no single setting that fixes this. It takes layers. Cloudflare filters at the edge, and Nginx opens only the pages the public needs and rate-limits the expensive ones for each visitor.

## How it's laid out

{% raw %}
```
          Internet visitor
                 │
                 ▼
┌──────────────────────────────────┐
│ Cloudflare (free plan)           │
│  • Proxied DNS (hides WAN IP)    │
│  • TLS, DDoS protection          │
│  • Turnstile, rate limiting rule │
└──────────────────────────────────┘
                 │  Cloudflare IPs only
                 ▼
┌──────────────────────────────────┐
│ Frontend Nginx (DMZ)             │
│  • Cloudflare + LAN allowlist    │
│  • Public path allowlist         │
│  • Per-visitor rate limit        │
└──────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────┐
│ Backend Nginx pool → app         │
│  • Turnstile token check         │
└──────────────────────────────────┘
```
{% endraw %}

I like each piece to have one job:

| Layer | Job |
| --- | --- |
| Cloudflare | Hides my WAN IP, handles public TLS, soaks up floods before they eat my home bandwidth |
| Frontend Nginx | Decides which paths the internet can reach, rate-limits expensive endpoints per real visitor |
| Backend Nginx | Only talks to the frontend proxy. Never the internet, never any other host |
| VLAN ACLs | Block any route to the backend and the services that doesn't come from the frontend proxy |
| App | Checks the Turnstile token so scripts can't use the public forms |

If you want to see where each piece sits on my network, see [Homelab Network Architecture and Traffic Flows](homelab_network_architecture_and_traffic_flows.md).

### Two proxies and a wall

All of this works best on top of a double reverse proxy, which I wrote up in [Reverse-Proxy](reverse-proxy.md). One proxy faces the internet and a separate one faces the services. Why bother? If I ever fat-finger the frontend config, or somebody gets into it, the services are still behind a second proxy and a network boundary. I'd rather not find out the hard way.

- **Frontend proxy.** Lives on an internet-facing VLAN (the DMZ) and only takes traffic from Cloudflare. It handles TLS, applies the path allowlist and rate limits, then hands off to the backend.
- **Backend proxy.** Lives on an internal VLAN and only takes traffic from the frontend proxy. Not the internet, not Cloudflare, not anybody else.
- **VLAN ACLs.** The gateway enforces the same rule at the network layer. Only the frontend proxy's address on the DMZ VLAN can reach the backend proxy. Everything else from the DMZ is denied.

The flow looks like this:

{% raw %}
```
Internet → Cloudflare → Frontend proxy (DMZ VLAN) → Backend proxy (internal VLAN) → Services
                         accepts Cloudflare only     accepts frontend proxy only
```
{% endraw %}

My gateway ACL rules are pretty simple:

| Source | Destination | Port | Action |
| --- | --- | --- | --- |
| Frontend proxy (DMZ VLAN) | Backend proxy (internal VLAN) | 80 | Allow |
| DMZ VLAN (any other host) | Internal VLANs | any | Deny |
| Internet | Backend proxy | any | Deny |

I also put the same rule in each backend server block, in case I ever goof up the ACLs. Use your frontend proxy's address:

{% raw %}
```
allow 192.0.2.10;    # frontend proxy only
deny  all;
```
{% endraw %}

Belt and suspenders. I've made enough mistakes in this homelab to know I'll make more.

How I set up the VLANs and rules is covered in [VLAN Architecture and Segmentation](vlan_architecture_and_segmentation.md), [DMZ Network Design and Implementation](dmz_network_design_and_implementation.md) and [Gateway VLAN ACL Rules](gateway_vlan_acl_rules.md).

## What Cloudflare gives you for free

I don't pay Cloudflare a dime for any of this. My base setup (proxied DNS, Full (Strict) TLS, router firewall) is on the [Cloudflare](cloudflare.md) page. For this project I added two more free features on top.

| Feature | What it does |
| --- | --- |
| Proxied DNS (orange cloud) | Visitors only ever see Cloudflare's IPs |
| Universal SSL + Full (Strict) | Public TLS at the edge, checked against the origin certificate |
| DDoS protection | Absorbs volumetric attacks before they reach my WAN link |
| Turnstile | Free CAPTCHA alternative. The page gets a token, and the app checks it before doing anything |
| Rate limiting rule | The free plan gives you one, matched on the URI path and counted per IP |

### Turnstile

The catch with Turnstile is that your app has to support it. The page shows the widget, and the server checks the token.

1. In the Cloudflare dashboard, open **Turnstile** and add a widget for your hostname.
2. Pick the **Managed** widget mode.
3. Give the site key to the page and the secret key to the app.
4. The app checks each token with Cloudflare's `siteverify` endpoint and rejects anything that fails.

If your app doesn't support Turnstile, skip it. The Nginx allowlist and rate limits still have your back.

### Rate limiting rule

On the free plan, the rule matches on the URI path, counts per IP, and uses a fixed 10-second window and a 10-second block. I pointed mine at the most expensive public endpoint.

1. Go to **Security → WAF → Rate limiting rules** and create a rule.
2. Expression: `(http.request.uri.path eq "/api/submit")`. Use your site's most expensive public endpoint.
3. Characteristics: **IP**.
4. Requests: a number a real person won't hit in 10 seconds. I used **3**.
5. Action: **Block**.

That's good enough to stop a flood at Cloudflare. Here's the rub though. A 10-second window can't do something like "3 a minute." That's why the Nginx limit stays in place as the backstop.

## Deciding what the public gets

First I needed to know what the public page actually calls. I opened the browser's developer tools, clicked the Network tab, and used the page like a visitor would. Every request it made went on my list. Everything else stays LAN-only.

What I like about an allowlist is that anything new the app adds later stays private until I open it on purpose.

| Path | Method | Who can reach it | Limits |
| --- | --- | --- | --- |
| `/` (public page) | GET | Everyone, through Cloudflare | |
| `/static/` | GET | Everyone, through Cloudflare | |
| `/api/submit` (expensive endpoint) | POST | Everyone, through Cloudflare | 3 a minute per visitor (burst 2), 1 in progress, 16 KB body, Turnstile in the app |
| Everything else: admin, upload, sync, API docs | any | LAN subnets only | 10 MB body for uploads |

Use the wrong method on a public path and you get a 403.

## Where this fits in my deployment

The site itself gets published with my [Configure An Inventory Host Web Service For A Reverse Proxy](configure_an_inventory_host_web_service_for_a_reverse_proxy.md) runbook, and its certificate comes from the [Request Web Certificates Runbook](request_web_certificates_runbook.md). Everything here is a layer on top of that.

**Heads up.** The site files on the proxy are managed by the deployment. Hand edits get overwritten on the next run, so make these changes part of your deployment. (I haven't fully done that yet myself. More on that at the end.)

## The Nginx config

All of this lives on the frontend Nginx server. I put three snippets in `/data/nginx/snippets/` and have the site file `/data/nginx/sites-enabled/app.refol.us.conf` include them.

**A note on paths.** I keep Nginx's files under `/data/nginx/`. A stock install usually uses `/etc/nginx/` instead (for example `/etc/nginx/snippets/` and `/etc/nginx/sites-enabled/`, or `/etc/nginx/conf.d/`). Adjust the paths to match your setup, here and in every `include` line below.

### Shared proxy settings: `app-proxy.conf`

This one tripped me up. A location block that sets any `proxy_set_header` loses all the headers it would have inherited. So I put the shared proxy settings in one file and include it in every location. Copy these from your site's existing `location /` block.

{% raw %}
```
proxy_pass http://backend;
proxy_set_header Host              $http_host;
proxy_set_header X-Real-IP         $remote_addr;
proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
proxy_set_header X-Forwarded-Proto $scheme;
proxy_set_header X-Forwarded-Host  app.refol.us;
proxy_http_version 1.1;
proxy_set_header Upgrade    $http_upgrade;
proxy_set_header Connection $http_connection;
proxy_connect_timeout 90;
proxy_send_timeout    90;
proxy_read_timeout    90;
```
{% endraw %}

### Rate-limit zones: `app-limits.conf`

These have to go in Nginx's `http` context, so this file gets included above the `server` block.

The tricky part is rate-limiting the real visitor. All internet traffic comes from Cloudflare IPs, so limiting by IP would lump everybody together. Cloudflare sends the visitor's real IP in a header called `CF-Connecting-IP`, so I rate-limit on that. LAN clients don't send it, so they fall back to their own address. Trusting that header is only safe because the server block lets in nothing but Cloudflare and the LAN.

{% raw %}
```
map $http_cf_connecting_ip $app_client {
    ""      $binary_remote_addr;
    default $http_cf_connecting_ip;
}
limit_req_zone  $app_client zone=app_submit:10m rate=3r/m;
limit_conn_zone $app_client zone=app_conn:10m;
```
{% endraw %}

Zone names have to be unique across every site on the proxy, so prefix them with the site name.

### Locations: `app-locations.conf`

This replaces the site's original `location /` block.

{% raw %}
```
# ---- Public: the page and the calls it makes ----
location = / {
    limit_except GET { deny all; }
    include /data/nginx/snippets/app-proxy.conf;
}

location /static/ {
    limit_except GET { deny all; }
    include /data/nginx/snippets/app-proxy.conf;
}

location = /api/submit {
    limit_except POST { deny all; }
    limit_req  zone=app_submit burst=2 nodelay;
    limit_conn app_conn 1;
    limit_req_status  429;
    limit_conn_status 429;
    client_max_body_size 16k;
    include /data/nginx/snippets/app-proxy.conf;
}

# ---- Everything else: LAN only ----
location / {
    allow 10.0.0.0/24;
    allow 192.168.2.0/24;
    allow 192.168.10.0/24;
    allow 192.168.20.0/24;
    deny all;

    client_max_body_size 10m;
    include /data/nginx/snippets/app-proxy.conf;
}
```
{% endraw %}

If your page expects JSON errors, add a named location that returns a JSON 429 body and point `error_page 429` at it.

### Site file: `app.refol.us.conf`

Only two changes here:

1. Above the `server {` line, add `include /data/nginx/snippets/app-limits.conf;`.
2. Replace the whole `location / { ... }` block with `include /data/nginx/snippets/app-locations.conf;`. Keep the existing `allow`, Cloudflare `include` and `deny all` lines above it.

The server-level rules don't change. Cloudflare and the LAN subnets get in, everyone else gets denied. TLS settings and certificates stay the same.

### Keep the Cloudflare ranges current

My server block's Cloudflare allowlist comes from `cloudflare-allow.conf` and `cloudflare-allow-ipv6.conf`, which the reverse proxy deployment writes. Cloudflare changes its ranges every so often, and a stale list starts handing 403s to real visitors. Every once in a while, compare the files against [cloudflare.com/ips](https://www.cloudflare.com/ips/) and redeploy if they changed.

After any change, test and reload:

{% raw %}
```
sudo nginx -t && sudo systemctl reload nginx
```
{% endraw %}

`nginx -t` needs root because it reads the TLS certificates under `/data/certs`.

## Testing it

Test from outside your network. I used my phone on cellular data. From the LAN every path is allowed, so a LAN test proves nothing.

{% raw %}
```
curl -s -o /dev/null -w '%{http_code}\n' https://app.refol.us/                 # 200
curl -s -o /dev/null -w '%{http_code}\n' https://app.refol.us/static/app.css   # 200
curl -s -o /dev/null -w '%{http_code}\n' https://app.refol.us/admin            # 403
curl -s -o /dev/null -w '%{http_code}\n' https://app.refol.us/api/submit       # 403 (GET)
```
{% endraw %}

Then open the page and use it normally. If you see a 403 in the browser's Network tab, you left a path off the allowlist.

To check the Nginx rate limit, fire off a quick burst. The first three requests make it to the app (and get a 403 if the app checks Turnstile). The rest get a 429 from Nginx:

{% raw %}
```
for i in 1 2 3 4 5; do
  curl -s -o /dev/null -w '%{http_code}\n' -X POST https://app.refol.us/api/submit
done
# expect: three app responses, then 429 429
```
{% endraw %}

Sometimes Cloudflare's rule blocks the burst first. **Security → Events** in the Cloudflare dashboard tells you which layer stopped it.

## If something breaks

The quickest way back is to redeploy the site without the changes. That restores the original site file.

In a pinch, on the frontend, put the original `location /` block back into the site's `.conf` file in place of the `include` line, remove the limits include, then:

{% raw %}
```
sudo nginx -t && sudo systemctl reload nginx
```
{% endraw %}

You can turn off the Cloudflare rate limiting rule from the dashboard without touching Nginx at all.

## Lessons learned

None of this was hard, but a few things caught me off guard. If you're setting up your own, here's what I'd tell you.

- **Some buttons will break for internet visitors.** Anything that calls a LAN-only endpoint returns a 403 from outside. That's expected. The app may need to hide those buttons for public visitors.
- **Don't turn on Nginx's real-IP module for these sites.** It seems like the obvious move, but with `set_real_ip_from` and `real_ip_header CF-Connecting-IP`, Nginx checks the visitor's IP against the allowlist instead of Cloudflare's, and every internet visitor gets a 403. The `$app_client` map gets the real IP to the rate limiter without changing what the allowlist sees.
- **Turnstile and Nginx do different jobs.** Turnstile stops scripts from using the public forms. Nginx's limits stop anyone from tying up the backend, even with requests Turnstile will reject anyway. Keep both.
- **Sites behind OAuth2 don't need any of this.** A site that requires sign-in through [OAuth2 Proxy](oauth2_proxy.md) is already closed to anonymous visitors. This is for pages that have to stay open to the public.
- **429s show up in the proxy metrics.** I keep an eye out for spikes using [Nginx Reverse Proxy Monitoring](nginx_reverse_proxy_monitoring.md).

## How I manage it

Most of these pieces are deployed with [Ansible](ansible.md). The rest I set up by hand in the Cloudflare dashboard or the Omada controller.

| Area | How it's managed | Page |
| --- | --- | --- |
| Site definition on the frontend and backend proxies | Ansible | [Configure An Inventory Host Web Service For A Reverse Proxy](configure_an_inventory_host_web_service_for_a_reverse_proxy\.md) |
| Cloudflare-only allowlist on the frontend proxy | Ansible | [Configure An Inventory Host Web Service For A Reverse Proxy](configure_an_inventory_host_web_service_for_a_reverse_proxy\.md) |
| TLS certificates | Ansible | [Request Web Certificates Runbook](request_web_certificates_runbook\.md) |
| Internal DNS (Pi-hole CNAME) | Ansible | [Ansible Pi-hole and DNS Management Runbook](ansible_pi-hole_and_dns_management_runbook\.md) |
| Reverse proxy metrics | Ansible | [Deploy nginx-prometheus-exporter to Reverse Proxy hosts](deploy_nginx-prometheus-exporter_to_reverse_proxy_hosts\.md) |
| Public DNS record | Cron script | [Automated Cloudflare DNS Updates](automated_cloudflare_dns_updates\.md) |
| SSL mode, Turnstile, rate limiting rule | Cloudflare dashboard, by hand | [Cloudflare](cloudflare.md) |
| VLANs and gateway ACLs | Omada controller, by hand | [VLAN Creation Procedure](vlan_creation_procedure\.md), [Gateway VLAN ACL Rules](gateway_vlan_acl_rules\.md) |
| Path allowlist and rate-limit snippets | Not automated yet | See below |

## What's next

There's one gap I still need to close, and it's on me. The per-site Nginx snippets aren't in my Ansible deployment yet. The site definitions in the reverse proxy runbook have no option for extra include files, so the snippets above are hand edits that the next deployment will overwrite. My `rproxy` role needs an option for per-site includes, and the runbook needs a section on how to use it. That's next on the list.

All in all, it was worth the effort. ROSIE is open to the public, and the admin side is still mine.

## Try it, or read more

- **Try ROSIE:** [https://rosie.refol.us](https://rosie.refol.us). The public page works from anywhere. The admin side doesn't, and that's the point.
- **How she was built:** [Building ROSIE](building_rosie.md), the story of going from zero to a local assistant on a $402 homelab server.
- **The reverse proxy setup:** [Reverse-Proxy](reverse-proxy.md), [Configure An Inventory Host Web Service For A Reverse Proxy](configure_an_inventory_host_web_service_for_a_reverse_proxy.md) and [Request Web Certificates Runbook](request_web_certificates_runbook.md).
- **Cloudflare:** [Cloudflare](cloudflare.md) and [Automated Cloudflare DNS Updates](automated_cloudflare_dns_updates.md).
- **The network underneath:** [Homelab Network Architecture and Traffic Flows](homelab_network_architecture_and_traffic_flows.md), [VLAN Architecture and Segmentation](vlan_architecture_and_segmentation.md), [DMZ Network Design and Implementation](dmz_network_design_and_implementation.md) and [Gateway VLAN ACL Rules](gateway_vlan_acl_rules.md).
- **Sites that need a sign-in instead:** [OAuth2 Proxy](oauth2_proxy.md) and [Reverse-Proxy with OAuth2 Integration](reverse-proxy_with_oauth2_integration.md).
- **Keeping an eye on it:** [Nginx Reverse Proxy Monitoring](nginx_reverse_proxy_monitoring.md).
