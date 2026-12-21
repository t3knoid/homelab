---
title: "Hosting a Website for Free on Azure Static Web Apps"
---

# Hosting a Website for Free on Azure Static Web Apps

The best way I know to work on my DevOps skills is to have something real to deploy. So I build applications with a requirement or two that isn’t conventional, the kind of thing a tutorial won’t hand you, and then figure out how to ship them. One of those projects is [CineFeedarr](https://cinefeedarr.app), which I vibe coded.

CineFeedarr turns curated film lists, starting with every film that has played at the Angelika Film Center in NYC since 1989, into feeds that Radarr can import. Its unusual requirement: hosting had to cost nothing (well almost nothing, I had to pay $0.99 for the domain name). No server to babysit and no monthly bill, but it still needed a database that changes every day. It runs on the Free plan of Azure Static Web Apps, and has since day one.

How the app itself works is a story for another post. This one is about the DevOps side: how it gets built, deployed and kept running for free, and the gotchas I hit along the way.

Everything below is in the repo at [t3knoid/CineFeedarr](https://github.com/t3knoid/CineFeedarr) if you want to copy it.

## What the Free plan gives you

Azure Static Web Apps is meant for static sites, but the Free plan is more generous than the name suggests. It includes a managed Azure Function, so you get a small API too. Here’s what you get and how much of it CineFeedarr uses:

|  | Free plan | CineFeedarr |
| --- | --- | --- |
| Storage per environment | 250 MB | About 40 MB per deploy: 8 MB of site, 32 MB of Function |
| Bandwidth | 100 GB a month, no overage | Pages and feeds are small; posters load from TMDB, not my site |
| Custom domains | 2, with free certificates | cinefeedarr.app and www |
| API | Managed Azure Functions | One Function |
| SLA | None | I can live with that |

The figures come from Microsoft’s [quotas](https://learn.microsoft.com/azure/static-web-apps/quotas) and [plans](https://learn.microsoft.com/azure/static-web-apps/plans) pages, as of December 2026. One catch: you can’t link your own separate Function App on Free. That needs the Standard plan. You get the managed one or nothing, and as it turns out, the managed one is plenty.

## The shape of it: static files plus one Function

The trick to staying on the Free plan is to do as much work as possible at build time. Almost all of CineFeedarr is plain files: about 1,700 HTML pages, the Radarr feeds and some JSON. They’re generated once a day and served straight from Azure’s edge. No server is doing anything when you load a page.

A few things can’t be pre-built, though. Custom feeds and the Explore page filter on whatever the visitor picks. Those requests go to `/api/*`, and Static Web Apps hands them to the managed Function. A rule in `staticwebapp.config.json` also rewrites the two custom feed URLs to the Function, so Radarr never knows the difference.

The Function is about as thin as I could make it. It has one HTTP trigger with a catch-all route, and the Azure-specific code is about 20 lines. Everything else is plain Python, the same code the static build uses. If I ever move hosts, I swap that one small file and keep the rest.

## Setting it up by hand first

Before automating anything, I did it once by hand in the Azure portal. It’s the quickest way to see what the pieces are, and it’s all you need if you don’t care about infrastructure as code.

1. In the [Azure portal](https://portal.azure.com), choose **Create a resource**, then **Static Web App**.
2. Pick or create a resource group, give the app a name (mine is `cinefeedarr`), and choose the **Free** plan and a region.
3. Under **Deployment details**, choose **Other**. If you pick GitHub here, Azure writes its own workflow into your repo. I wanted my own workflow, deploying with a token, so Azure doesn’t need access to the repo at all.
4. Select **Review + create**, then **Create**. It’s ready in under a minute.
5. Open the app’s **Overview**, select **Manage deployment token** and copy it. That becomes the `SWA_DEPLOYMENT_TOKEN` secret.
6. Under **Settings → Environment variables** (Production), add `BUILD_TOKEN` with a long random value. Any long random string works; `openssl rand -hex 32` will make one. The Function reads it to protect the database download.
7. In the GitHub repo, go to **Settings → Secrets and variables → Actions** and add three repository secrets: `TMDB_API_KEY`, `BUILD_TOKEN` (the same value as step 6) and `SWA_DEPLOYMENT_TOKEN`.
8. On the **Actions** tab, run the **Build and deploy** workflow and tick **Re-scan every page of the source list**. The first run builds the database from scratch, which takes about an hour. When it finishes, the site is live at the `*.azurestaticapps.net` address on the app’s Overview page.
9. Back in the app, open **Custom domains → Add → Custom domain on other DNS**, enter your domain, and choose **TXT** validation for the apex. Azure shows a TXT record to add at your DNS provider, and that’s where it stops and waits for you to prove you own the domain. I pick that up in [Custom domain, Cloudflare and rate limiting](#mwkmq4k71x0.15354) below.

One tip: until the domain is bound, point `PUBLIC_BASE_URL` and `SITE_URL` in `build.yml` at the `*.azurestaticapps.net` address, or the links and the database download will aim at a domain that doesn’t answer yet.

If you’d rather skip the portal, the Azure CLI does steps 1 to 6 in three commands:

{% raw %}
```bash
az staticwebapp create -n cinefeedarr -g cinefeedarr --location eastus2 --sku Free
az staticwebapp secrets list -n cinefeedarr -g cinefeedarr --query "properties.apiKey" -o tsv
az staticwebapp appsettings set -n cinefeedarr -g cinefeedarr --setting-names BUILD_TOKEN=<token>
```
{% endraw %}

## Infrastructure as code with Bicep

Clicking through the portal works fine, but then the setup only lives in my head. So I also wrote it in Bicep, and now it lives in the repo next to the code. Pick one approach or the other, not both, so the app’s settings have a single source. The template in `azure/main.bicep` creates the Static Web App on the Free SKU, sets its one app setting and binds the two custom domains. The parameters file holds only non-secret values: name, region and domain.

{% raw %}
```bash
az login
az group create -n cinefeedarr -l eastus2
export BUILD_TOKEN=<your build token>
az deployment group what-if -g cinefeedarr -f azure/main.bicep -p azure/main.bicepparam
az deployment group create  -g cinefeedarr -f azure/main.bicep -p azure/main.bicepparam
```
{% endraw %}

A few things I learned doing it this way:

- **Keep secrets out of the parameters file.** It reads the build token with `readEnvironmentVariable('BUILD_TOKEN')`, so nothing secret gets committed.
- **Don’t output the deployment token.** Deployment outputs stay in the resource group’s history, where anyone who can read the group can see them. Fetch it once with `az staticwebapp secrets list` instead.
- **App settings are replaced on every deploy.** Anything you add in the portal disappears next time unless it’s in the template too.
- **Bind domains on the second run.** Azure waits for a custom domain to validate, so binding it before the DNS records exist stalls the deployment. On a new app, deploy with `-p bindDomains=false` first, set up DNS, then deploy again.
- **Run `what-if` first.** It shows exactly what will change before anything does.

The pipeline needs three GitHub secrets, and that’s it: `TMDB_API_KEY` for the data, `BUILD_TOKEN` (more on that below) and `SWA_DEPLOYMENT_TOKEN` for the deploy. There’s no service principal, and no second resource with its own credentials.

## The pipeline: GitHub Actions on a schedule

There are two workflows. `ci.yml` runs on every push and pull request: Ruff, then pytest on Python 3.11 and 3.12. `build.yml` is the one that matters here. It rebuilds and deploys the site every day at 06:00 UTC, and does a full rescan of the source list on Sundays. There’s also a manual button with a checkbox to force a full rescan.

The rule I stuck to: **the workflow only calls the same commands I run on my own machine.**

{% raw %}
```yaml
- run: python -m cinefeedarr fetch-db
- run: python -m cinefeedarr sync
- run: python -m cinefeedarr build
- run: python -m cinefeedarr deploy
  env:
    SWA_DEPLOYMENT_TOKEN: ${{ secrets.SWA_DEPLOYMENT_TOKEN }}
```
{% endraw %}

No logic hides in YAML that I can’t run locally. If something breaks, I run the same command at my desk and see the same error. The `deploy` command wraps the Static Web Apps CLI through `npx`, so the runner needs Node as well as Python.

Two small settings do a lot of work:

- **`concurrency` with `cancel-in-progress: false`.** Only one build runs at a time, and a queued run waits instead of killing one that’s halfway through deploying.
- **Fail before deploy.** Deploy is the last step. If the sync or build fails, the job stops, and the live site keeps its last good version. Nobody ever sees a half-built site.

## Gotchas with the managed Function

The managed Function is free, but it comes with strings attached. These are the ones that cost me time:

1. **Azure picks the Python version.** The managed runtime tops out at Python 3.11, set with `"apiRuntime": "python:3.11"` in `staticwebapp.config.json`. The build itself runs on 3.12, so CI tests both to make sure the Function code still works on 3.11.
2. **It won’t install your packages.** When you deploy a pre-built API with the SWA CLI, Azure doesn’t run `pip install` from `requirements.txt`. Every `/api/*` route just returns a 500, because the Function can’t import anything. The fix is to bundle the packages yourself. The build runs pip with `--platform manylinux2014_x86_64 --python-version 3.11 --only-binary=:all:` into a `python_packages/` folder, so it gets the right Linux wheels even when you build on Windows or a Mac. The entry point adds that folder to `sys.path`. As a guard, `deploy` refuses to run if the folder is missing.
3. **The packages are most of your deploy.** Those wheels are about 30 MB of the 40 MB deploy. That’s still far under the 250 MB limit, but it’s worth knowing where the space goes.
4. **Site and API deploy together.** Each deploy replaces both. There’s no shipping a quick API fix without redeploying the site, which for me is a feature: the pages and the API can never drift apart.

One nice side effect of keeping the Azure layer thin: the local `preview` command runs the real Function code over Python’s built-in web server. I never had to install Azure Functions Core Tools, and the tests call the Function’s code directly.

## Keeping state with no storage

This was the most interesting problem. The site is built from a SQLite database that each build updates, and a first build from scratch takes about an hour. Static Web Apps has no storage that survives between deploys, and GitHub runners start empty every time. So where does yesterday’s database come from?

It rides along with the deploy:

1. The build puts the database inside the Function’s folder, not the public site, so it’s never downloadable as a file.
2. The Function opens it read-only and immutable. Its file system is read-only anyway.
3. A compressed copy sits next to it, served by `/api/internal/catalog-db`. That endpoint wants the `BUILD_TOKEN`, which is a GitHub secret and an app setting on the Function. Without a matching token, it answers 404 to everyone.
4. The next build’s first step, `fetch-db`, downloads that copy, updates it, and deploys the new one.

No storage account, no database server, no extra cost. If the download ever fails, the build just does a full sync and carries on, so a bad day costs an hour of runner time, not an outage.

Keeping the database private also keeps me on the right side of TMDB’s terms. I show TMDB data on my own pages, with attribution, and never hand out a bulk copy of it.

## Custom domain, Cloudflare and rate limiting

The Free plan gives you two custom domains with free, auto-renewing certificates. I use the apex `cinefeedarr.app` and `www`, with DNS at Cloudflare. The apex can’t take a plain CNAME, so Azure validates it with a TXT record, and a flattened CNAME points it at the app’s `*.azurestaticapps.net` address.

**The gotcha:** leave the Cloudflare records on **DNS only** (grey cloud) until Azure shows both domains as Ready. A proxied record hides the Azure address, and `www` never validates.

Once both domains were validated, I turned the proxy on, for one reason: rate limiting. The static pages are served from Azure’s edge and cost nothing per request. The Function is the only part that does real work, so it’s the only part worth protecting. Cloudflare’s free plan includes one rate-limiting rule, and that’s all I needed:

| Setting | Value |
| --- | --- |
| Matches | Paths starting with `/api/`, plus `/feeds/custom.rss` and `/feeds/custom.json` |
| Counted by | IP address |
| Limit | 40 requests per 10 seconds |
| Action | Block for 10 seconds (HTTP 429) |

Forty per 10 seconds sounds stingy, but nobody normal gets near it. The Explore page waits 300 ms after each change before it calls the Function. Radarr polls a feed once every few hours. Paging through the whole catalog takes fewer than 10 requests. There are no API keys or bot checks, so Radarr and other apps keep working.

Two settings to get right when you turn the proxy on:

- **SSL/TLS mode must be Full (strict).** On Flexible, Cloudflare talks to Azure over HTTP, Azure redirects to HTTPS, and the browser loops forever.
- **Watch certificate renewals.** Azure renews its free certificates automatically. If a renewal ever fails while the proxy is on, Full (strict) refuses the expired certificate and the site shows a 526. The fix is to drop back to DNS only until Azure catches up.

## Verdict

For a site that costs nothing to run, I’m pretty pleased. It rebuilds itself every morning, deploys only when the build is good, and keeps its own state without a storage account. My only bills are the domain name and the occasional hour of free GitHub runner time.

The trade-offs are real, though:

- No SLA on the Free plan.
- Azure picks the Function’s Python version, and right now it’s 3.11.
- The site and API can’t be deployed separately.
- No bring-your-own Function App unless you pay for Standard.

None of those matter for a hobby site. If you’re hosting something small that’s mostly static with a bit of API, I’d start here before paying for anything.

Next time I’ll get into the app itself: scraping the Angelika’s history from Letterboxd, matching about 2,000 films to TMDB, and turning it all into Radarr feeds. Until then, the site is at [cinefeedarr.app](https://cinefeedarr.app), and the code is at [t3knoid/CineFeedarr](https://github.com/t3knoid/CineFeedarr).

## References

**Azure Static Web Apps**

- [What is Azure Static Web Apps?](https://learn.microsoft.com/azure/static-web-apps/overview)
- [Hosting plans](https://learn.microsoft.com/azure/static-web-apps/plans): what Free includes compared with Standard
- [Quotas](https://learn.microsoft.com/azure/static-web-apps/quotas): storage, bandwidth and custom domain limits
- [Static Web Apps CLI](https://azure.github.io/static-web-apps-cli/): the tool behind the `deploy` step

**Azure Functions**

- [API support in Azure Static Web Apps with Azure Functions](https://learn.microsoft.com/azure/static-web-apps/apis-functions): managed Functions compared with bring-your-own (note the document lags behind only listing Python 3.8, Python 3.9 or Python 3.10 support for managed Functions).
- [Python developer reference for Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-reference-python): covers the v1 programming model (`function.json` plus `__init__.py`) that CineFeedarr uses

**Bicep**

- [What is Bicep?](https://learn.microsoft.com/azure/azure-resource-manager/bicep/overview)
- [Microsoft.Web/staticSites resource reference](https://learn.microsoft.com/azure/templates/microsoft.web/staticsites): every property the template can set

**Cloudflare**

- [Rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/): how the rules work, and how many each plan includes

# Hosting for $0 on Azure: LinkedIn series

Seven teaser posts, one per section of the main post, each linking back to it. Swap in the blog post’s URL wherever it says \[link to full post\].

## Part 1: My hosting bill was $0.99

I build apps with odd requirements so I have something real to practice DevOps on. The latest one had a simple rule: hosting can’t cost anything.

**The app:** CineFeedarr turns curated film lists, starting with every film the Angelika Film Center in NYC has shown since 1989, into feeds Radarr can import. I vibe coded it. The deploy was the part I wanted to learn.

**The catch:** no server to babysit and no monthly bill, but it still needs a database that changes every day.

**The result:** it runs on the Free plan of Azure Static Web Apps. The only thing I paid for was the domain, at $0.99.

In the full post I line up what the Free plan gives you (250 MB of storage, 100 GB of bandwidth a month, two custom domains and a managed Azure Function) against what the site actually uses. Spoiler: about 40 MB.

**The takeaway:** the Free plan is a lot more generous than the name suggests.

What’s the most you’ve paid to host a hobby project?

Stay tuned... next post: how a “static” site still gets an API.

Part 1 of 7 in Hosting for $0 on Azure.\
Read the full post: \[link to full post\]\
The site: https://cinefeedarr.app\
The code: https://github.com/t3knoid/CineFeedarr

## Part 2: A static site that still has an API

The trick to staying free is doing as much of the work as possible before anyone visits.

**The static part:** about 1,700 HTML pages, the Radarr feeds and some JSON. They’re built once a day and served straight from Azure’s edge. No server lifts a finger when you load a page.

**The exception:** custom feeds and the Explore page filter on whatever the visitor picks, so they can’t be pre-built. Those requests go to /api/\*, and Static Web Apps hands them to a managed Azure Function. Radarr never knows the difference.

**The thin layer:** the Azure-specific code is about 20 lines. Everything else is plain Python that the static build already uses. If I ever move hosts, I swap one small file.

**The takeaway:** keep the cloud-specific part small enough to throw away.

How much of your app would you have to rewrite to change clouds?

Stay tuned... next post: clicking through the portal, then doing it all again in Bicep.

Part 2 of 7 in Hosting for $0 on Azure. Read the full post: \[link to full post\]

## Part 3: Click it once, then write it down

I set up the Static Web App by hand before automating anything. It’s the fastest way to learn what the pieces are.

**The portal:** create a Static Web App on the Free plan, and pick “Other” as the deployment source. My own workflow deploys with a token, so Azure never needs access to the repo.

**The problem:** after that, the setup only lives in my head.

**The fix:** a Bicep template in the repo that creates the app, sets its one app setting and binds the custom domains.

A few things I learned along the way: read secrets from an environment variable, not the parameters file. Don’t output the deployment token, because outputs stay in the deployment history. And bind the domains on the second run, or the deploy stalls waiting for DNS.

**The takeaway:** do it by hand once to learn it, then write it as code so you never have to remember it.

Do you click first or code first when you meet a new cloud service?

Stay tuned... next post: a pipeline that runs the same commands I do.

Part 3 of 7 in Hosting for $0 on Azure. Read the full post, with the step-by-step portal setup: \[link to full post\]

## Part 4: No logic hiding in YAML

When my pipeline breaks, I want to reproduce it at my desk with one command.

**The rule:** GitHub Actions only calls the same four commands I run locally: fetch-db, sync, build and deploy. No clever scripting in the workflow file.

**The schedule:** the site rebuilds itself every morning at 06:00 UTC, with a full rescan of the source list on Sundays.

**Two small settings that do a lot:** concurrency with cancel-in-progress set to false, so a queued run waits instead of killing one that’s mid-deploy. And deploy is always the last step, so a failed build leaves the live site on its last good version.

**The takeaway:** a pipeline should be a scheduler, not a second codebase.

How much of your build only works in CI?

Stay tuned... next post: the managed Function gotcha that turns every API call into a 500.

Part 4 of 7 in Hosting for $0 on Azure. Read the full post: \[link to full post\]

## Part 5: Every route returns a 500

Deploy a Python API to Azure Static Web Apps the wrong way and every single route returns a 500. The code is fine. The packages just aren’t there.

**The cause:** when you deploy a pre-built API with the SWA CLI, Azure doesn’t run pip install from requirements.txt. The Function can’t import anything.

**The fix:** bundle the packages yourself. The build runs pip with --platform manylinux2014\_x86\_64 and --python-version 3.11 into a python\_packages folder, so it gets Linux wheels even when you build on Windows or a Mac. The deploy step refuses to run if that folder is missing.

**The other string attached:** Azure picks the Python version, and right now that’s 3.11. So CI tests on 3.11 and 3.12.

**The takeaway:** “managed” means someone else made some choices for you. Find out which ones before they find you.

What managed-service gotcha has cost you the most time?

Stay tuned... next post: where do you keep a database when there’s no storage?

Part 5 of 7 in Hosting for $0 on Azure. Read the full post: \[link to full post\]

## Part 6: Where does yesterday’s database live?

The site rebuilds every day from a SQLite database. Static Web Apps has no storage that survives a deploy, and GitHub runners start empty every time. So where does yesterday’s database come from?

**The answer:** it rides along with the deploy.

**How:** the database ships inside the Function’s folder, never the public site. The Function opens it read-only. A compressed copy sits behind an endpoint that only answers to a build token. The next build’s first step downloads it, updates it and deploys the new one.

**The safety net:** if the download ever fails, the build does a full sync from scratch. A bad day costs an hour of runner time, not an outage.

No storage account, no database server, no bill.

**The takeaway:** sometimes the cheapest storage you have is the deploy itself.

Have you ever kept state somewhere it wasn’t really meant to go?

Stay tuned... next post: one Cloudflare setting that stops your custom domain from validating.

Part 6 of 7 in Hosting for $0 on Azure. Read the full post: \[link to full post\]

## Part 7: Leave the cloud grey

One Cloudflare setting will stop your Azure custom domain from ever validating.

**The gotcha:** keep the DNS records on DNS only (the grey cloud) until Azure shows both domains as Ready. A proxied record hides the Azure address, and www never validates.

**Then turn the proxy on:** for one reason, rate limiting. The static pages cost nothing per request. The Function is the only part doing real work, so it’s the only part worth protecting. Cloudflare’s free plan includes one rate-limiting rule: 40 requests per 10 seconds per IP on /api/ and the custom feeds. Normal visitors and Radarr never come close.

**Don’t pick Flexible SSL:** Cloudflare talks to Azure over HTTP, Azure redirects to HTTPS, and the browser loops forever. Use Full (strict).

**The takeaway:** protect the part that costs you something, and leave the rest alone.

Rate limits or bot checks: which do you reach for first?

Stay tuned... next post: how the app itself works, from Letterboxd to Radarr.

Part 7 of 7 in Hosting for $0 on Azure. Read the full post: \[link to full post\]
