---
title: "Omada OpenVPN Connects but No Traffic Passes"
---

# Omada OpenVPN Connects but No Traffic Passes

## Purpose

Document the resolution for an Omada Client-to-Site OpenVPN issue where the VPN successfully connects and installs routes, but no internal or Internet traffic passes through the tunnel.

## Symptoms

The OpenVPN client appeared to connect normally:

- OpenVPN reported the VPN as connected.
- The client received an address from the VPN pool.
- Full-tunnel routes were installed on the client.
- The configured internal DNS server was assigned to the client.
- Internal networks were unreachable.
- The internal DNS server was unreachable.
- Public Internet addresses were also unreachable through the full tunnel.

### Observed configuration

{% raw %}
```text
VPN Type:       OpenVPN Client-to-Site
Tunnel Mode:    Full
Protocol:       UDP
Port:           1194
VPN Pool:       10.0.0.0/24
Internal DNS:   192.168.20.253
```
{% endraw %}

A connected Windows client received an address such as:

{% raw %}
```text
VPN client IP:  10.0.0.6
VPN gateway:    10.0.0.5
```
{% endraw %}

## Initial Evidence

The Windows route table showed that the VPN client had successfully installed full-tunnel routes:

{% raw %}
```text
0.0.0.0      128.0.0.0    10.0.0.5    10.0.0.6
128.0.0.0    128.0.0.0    10.0.0.5    10.0.0.6
```
{% endraw %}

A route to the internal DNS server was also present:

{% raw %}
```text
192.168.20.253  255.255.255.255  10.0.0.5  10.0.0.6
```
{% endraw %}

The DNS configuration was correct, but queries timed out:

{% raw %}
```text
C:\> nslookup google.com
DNS request timed out.
Server:  UnKnown
Address:  192.168.20.253
```
{% endraw %}

Direct connectivity to internal hosts and public Internet addresses also failed.

## Important Finding: ACLs Were Not Required

No special Omada Gateway ACL rules were required to allow the OpenVPN clients to access the internal networks.

Creating VPN-specific ACL permit rules did not resolve the problem because ACLs were not the root cause.

Do not assume that an OpenVPN client requires a special VPN-to-LAN ACL merely because internal hosts are unreachable. First establish whether traffic is successfully passing through the OpenVPN data channel.

Existing ACLs may still intentionally restrict particular networks or services, but additional VPN-specific ACLs were not necessary in this incident.

## Root Cause

The Omada-generated OpenVPN client configuration contained:

{% raw %}
```text
comp-lzo no
```
{% endraw %}

The VPN control connection could establish successfully, but usable data traffic was not passing through the tunnel.

The relevant portion of the original configuration was:

{% raw %}
```text
client
dev tun
proto udp
float
nobind
cipher AES-128-CBC
comp-lzo no
resolv-retry infinite
remote-cert-tls server
persist-key
auth-user-pass
remote <PUBLIC-IP> 1194
```
{% endraw %}

## Resolution

Change:

{% raw %}
```text
comp-lzo no
```
{% endraw %}

to:

{% raw %}
```text
comp-lzo adaptive
```
{% endraw %}

The corrected portion becomes:

{% raw %}
```text
client
dev tun
proto udp
float
nobind
cipher AES-128-CBC
comp-lzo adaptive
resolv-retry infinite
remote-cert-tls server
persist-key
auth-user-pass
remote <PUBLIC-IP> 1194
```
{% endraw %}

Then:

1. Save the modified configuration as a new `.ovpn` file.
2. Remove or replace the existing profile in OpenVPN Connect.
3. Import the modified profile.
4. Reconnect to the VPN.
5. Verify Internet, LAN, and DNS connectivity.

## Validation

Do not consider the VPN functional solely because OpenVPN reports **Connected**.

### 1. Verify VPN addressing

{% raw %}
```powershell
ipconfig
```
{% endraw %}

Confirm the client receives an address from the configured VPN pool.

### 2. Verify routes

{% raw %}
```powershell
route print
```
{% endraw %}

For a Full Tunnel configuration, verify that the expected VPN routes are installed.

### 3. Test public connectivity without DNS

{% raw %}
```powershell
ping 8.8.8.8
```
{% endraw %}

or:

{% raw %}
```powershell
Test-NetConnection 1.1.1.1 -Port 443
```
{% endraw %}

### 4. Test an internal gateway

{% raw %}
```powershell
ping 192.168.20.1
```
{% endraw %}

Use the actual gateway address for the target internal VLAN.

### 5. Test the internal DNS server explicitly

{% raw %}
```powershell
nslookup google.com 192.168.20.253
```
{% endraw %}

Then test an internal DNS record if applicable.

## Troubleshooting Sequence

Use this order when an Omada OpenVPN client reports connected but cannot access resources:

1. Confirm that OpenVPN reports **Connected**.
2. Confirm that the client received an address from the VPN pool.
3. Check `route print` and verify that the expected routes were installed.
4. Test a public IP address without relying on DNS.
5. Test an internal gateway by IP address.
6. If both Internet and LAN traffic fail, investigate the VPN data channel before DNS or application-specific troubleshooting.
7. Inspect the exported `.ovpn` profile.
8. Check for `comp-lzo no`.
9. Change it to `comp-lzo adaptive`.
10. Reimport the profile and reconnect.
11. Retest Internet connectivity, internal LAN connectivity, and DNS.

## Lessons Learned

### Connected does not mean functional

A successful VPN connection can coexist with a nonfunctional data path.

In this incident:

{% raw %}
```text
VPN connection    WORKING
IP assignment     WORKING
Route injection   WORKING
DNS assignment    WORKING
Data traffic      NOT WORKING
```
{% endraw %}

### Test without DNS early

If DNS queries time out, test IP connectivity before treating the problem as a DNS issue.

Useful tests include:

{% raw %}
```powershell
ping 8.8.8.8
Test-NetConnection 1.1.1.1 -Port 443
ping <internal-gateway>
```
{% endraw %}

If both public and internal IP connectivity fail, DNS is only a symptom of the larger problem.

### Check routes before adding routes

Always inspect the client's routing table before creating static routes:

{% raw %}
```powershell
route print
```
{% endraw %}

If the destination is already routed through the VPN, adding another Windows route is unlikely to solve the problem.

### Do not create unnecessary ACLs

VPN-specific ACL rules were not necessary for internal network access in this environment.

If the VPN connects and no traffic passes at all, troubleshoot the tunnel and client profile before introducing additional ACL rules. Additional ACLs can complicate diagnosis and may accidentally broaden access beyond the intended security policy.

## Quick Reference

**Symptom:**

{% raw %}
```text
Omada OpenVPN connects successfully, but LAN, DNS, and Internet traffic fail.
```
{% endraw %}

**Check the exported profile for:**

{% raw %}
```text
comp-lzo no
```
{% endraw %}

**Working change in this incident:**

{% raw %}
```text
comp-lzo adaptive
```
{% endraw %}

**After changing it:**

{% raw %}
```text
Reimport profile -> Reconnect -> Test public IP -> Test LAN -> Test DNS
```
{% endraw %}

## Final Resolution

The incident was resolved by changing the Omada-generated OpenVPN profile from:

{% raw %}
```text
comp-lzo no
```
{% endraw %}

to:

{% raw %}
```text
comp-lzo adaptive
```
{% endraw %}

No special ACL rules were required to provide VPN clients access to the internal networks.
