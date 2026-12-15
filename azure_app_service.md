---
title: "Azure App Service"
---

# ☁ Azure App Service

**Azure App Service** is managed (PaaS) compute in Azure. In this homelab it runs workloads that
must be reachable from the internet without exposing the homelab itself. Microsoft runs the
servers, the operating system and HTTPS. Everything else on this platform runs on the
[Proxmox](proxmox.md) cluster.

You give App Service your code and a start command. It builds the app, runs it in a container,
and serves it at `https://<app-name>.azurewebsites.net` with a valid certificate. There's no VM
to patch, no [reverse proxy](reverse-proxy.md) entry, and no firewall port to open at home.

{{toc}}

## 🧩 How App Service Fits Into the Homelab

* **Public-facing apps without exposing the homelab.** An app on App Service never needs a path
  through [Cloudflare](cloudflare.md) or the reverse proxy into the home network.
* **Complements Proxmox; doesn't replace it.** Long-running services, media, storage and
  anything that needs the LAN stay on Proxmox VMs and [Docker](docker.md).
* **Identity comes from [Microsoft Entra ID](microsoft_entra_id.md).** GitHub Actions deploys through an
  [Application Registration](application_registration.md) and [Service Principal](service_principal.md) with OpenID Connect, so no Azure
  password is stored anywhere. Apps can also use Entra ID for their own logins.
* **Deployed from [GitHub](github.md).** Code lives in GitHub, and a GitHub Actions workflow tests and
  deploys it on every push.
* **Free tier first.** Workloads are designed to fit the Free (F1) tier (see the limits
  below).

## 🧱 Core Concepts

### 📁 Resource Group

A folder for related Azure resources. Each app gets its own resource group, so deleting the
group removes everything the app used.

### 📦 App Service Plan

The compute you pay for: the **tier** (F1, B1, P1v3…), the **OS** (Linux or Windows) and the
**region**. Several web apps can share one plan, and its tier can be changed later without
redeploying.

### 🌐 Web App

The app itself, at `https://<app-name>.azurewebsites.net`. It has its own:

* **runtime** (e.g. `PYTHON:3.12`);
* **startup command**;
* **app settings**: key/value pairs passed to the app as environment variables. This is where
  configuration and secrets go. Changing an app setting restarts the app.

### 🛠 Kudu and Oryx

* **Kudu** (`https://<app-name>.scm.azurewebsites.net`) is the deployment engine. It has a file
  browser, log streams and an SSH console into the running container.
* **Oryx** builds the app during a deploy. With `SCM_DO_BUILD_DURING_DEPLOYMENT=true`, it creates
  a Python virtual environment and runs `pip install -r requirements.txt`.

### 💾 Storage

Only **`/home`** survives restarts and redeploys. Everything else in the container is reset
when it restarts, so keep any data the app needs under `/home`.

### 🔑 Deployment Identity (OIDC)

GitHub Actions signs in to Azure with a short-lived OpenID Connect token instead of a stored
secret. The trust is set up once:

{% raw %}
```
GitHub Actions workflow ──(OIDC token)──► Entra ID app registration
   repo:<owner>/<repo>                      federated credential trusts only this repo + environment
   environment:<name>                              │
                                                   ▼
                                           Service principal ──(Contributor on ONE web app)──► Web App
```
{% endraw %}

## 📉 Free Tier (F1) Limits

| Limit | Effect | Workaround |
|---|---|---|
| **60 CPU minutes per day** | Once used up, Azure stops the app until the daily reset. | Keep heavy or public traffic off the app, e.g. serve the public part from a static host. |
| **No Always On** | The app unloads after about 20 idle minutes. The next request waits 10–30 s for a cold start. | Fine for admin tools. Always On needs Basic (B1) or higher. |
| **No custom domains or TLS bindings** | Only `<app-name>.azurewebsites.net`. | Use the default name, which already has a valid certificate. A custom domain needs B1 (about US$13 a month). |
| **1 GB RAM, 1 GB storage, shared CPU** | Fine for a small FastAPI or Flask app. | |
| **One instance; no slots, autoscale, backups or VNet integration** | Deploys restart the app in place. | |

Microsoft changes these terms from time to time. Check the current figures on the
[App Service pricing page](https://azure.microsoft.com/pricing/details/app-service/linux/).

> ⚡ **Important:** an F1 plan costs nothing, but other resources (Key Vault, Application
> Insights, storage accounts) are cheap, not free. Set a **budget with an alert** on the
> subscription under **Cost Management → Budgets** before experimenting.

### When to Move Off F1

Move to **Basic (B1)** when an app needs a custom domain (e.g. `edit.refol.us`), Always On, or
more than 60 CPU minutes a day:

{% raw %}
```bash
az appservice plan update --resource-group <resource-group> --name <plan-name> --sku B1
```
{% endraw %}

The app, its settings and its `/home` data stay as they are.

## 🧩 Workloads on App Service

| Workload | What runs on App Service | Page |
|---|---|---|
| **Recipe Picker** | The admin login and recipe editor. The public site is on GitHub Pages. | [Recipe Picker](recipe_picker.md) |

## 🏃 Runbooks

| Runbook | Description |
|---|---|
| **[Deploy a Python Web App to Azure App Service Runbook](deploy_a_python_web_app_to_azure_app_service_runbook.md)** | Step-by-step instructions to create an F1 web app, configure it and deploy a Python app by hand. |
| **[Configure GitHub Actions Deployment to Azure App Service Runbook](configure_github_actions_deployment_to_azure_app_service_runbook.md)** | Set up OIDC so a GitHub Actions workflow deploys to a web app without a stored secret. |
| **[Deploy Recipe Picker Editor to Azure App Service Runbook](deploy_recipe_picker_editor_to_azure_app_service_runbook.md)** | Step-by-step instructions to deploy or rebuild the Recipe Picker editor. |
| **[Rotate Recipe Picker GitHub Token Runbook](rotate_recipe_picker_github_token_runbook.md)** | Replace the GitHub token the Recipe Picker editor uses to publish. |
| **[Azure App Service Troubleshooting Runbook](azure_app_service_troubleshooting_runbook.md)** | Find out why a web app won't start, is slow, or has stopped. |

## 💡 Lessons Learned

* **Design for the tier.** Putting public pages on a static host and only the admin part on App
  Service is what made F1 workable.
* **Treat the App Service disk as a cache.** Keep the real data in Git or another store, so the
  app can be deleted and rebuilt from code and settings in minutes.
* **Behind App Service's front end, read the client address carefully.** It arrives in
  `X-Forwarded-For` with a port appended (`203.0.113.9:51234`). An app that rate-limits by IP
  must read the right-most entry and strip the port.
* **Prefer OIDC to publish profiles.** No secret is stored in GitHub, and the role is limited to
  one web app.
* **Each setting change restarts the app.** Set app settings in one `az webapp config
  appsettings set` call.

## 📘 Related Pages

* **[Microsoft Entra ID](microsoft_entra_id.md)** — identity platform behind deployments and app logins.
* **[Application Registration](application_registration.md)** — the deployment identity is an app registration.
* **[Service Principal](service_principal.md)** — the identity the deploy workflow signs in as.
* **[GitHub](github.md)** — source code and the GitHub Actions deploy workflows.
* **[Cloudflare](cloudflare.md)** — the public edge for self-hosted services, which App Service apps don't need.
* **[Proxmox](proxmox.md)** — where all other workloads run.

### External References

* [Configure a Linux Python app for App Service](https://learn.microsoft.com/azure/app-service/configure-language-python)
* [App Service on Linux FAQ](https://learn.microsoft.com/azure/app-service/faq-app-service-linux)
* [Deploy to App Service with GitHub Actions](https://learn.microsoft.com/azure/app-service/deploy-github-actions)
* [Key Vault references for App Service](https://learn.microsoft.com/azure/app-service/app-service-key-vault-references)

## ✅ Summary

Azure App Service is the homelab's managed compute for public-facing web apps. It runs them
without opening the home network, deploys them from GitHub with OIDC, and keeps them on the Free
tier by putting only the small, rarely used parts of each app there.
