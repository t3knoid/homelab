---
title: "Recipe Picker"
---

# 🍲 Recipe Picker

**Recipe Picker** is the family recipe site at [recipepicker.refol.us](https://recipepicker.refol.us). It has no database: each recipe is one YAML file in the [t3knoid/recipepicker](https://github.com/t3knoid/recipepicker) GitHub repository. A build step turns the files into a static site with search, a servings scaler and a read-only JSON API.

Unlike the other workloads, nothing of Recipe Picker runs on [Proxmox](proxmox.md). The public site is on GitHub Pages, and the editor is on [Azure App Service](azure_app_service.md).

{{toc}}

## 🧭 How It's Hosted

The site is split into a **static half** that visitors read and an **active half** that only the admin uses. Git connects them.

{% raw %}
```
visitors ──► recipepicker.refol.us              GitHub Pages: static site, custom domain, HTTPS
                     │ footer link "Admin login"
admin ─────► <app-name>.azurewebsites.net       Azure App Service (F1): login + editor
                     │ Publish = one commit through the GitHub API
                     ▼
             GitHub repo (recipes/*.yaml) ──► GitHub Actions builds and deploys the Pages site
```
{% endraw %}

| Part | Runs on | Deployed by |
|---|---|---|
| Public site (pages, search, JSON API) | GitHub Pages, custom domain via [Cloudflare](cloudflare.md) DNS | `.github/workflows/pages.yml` on every push to `main` |
| Editor (admin login, editor, Publish) | [Azure App Service](azure_app_service.md), Free (F1) tier | `.github/workflows/azure-editor.yml` when the code changes |
| Recipes (the data) | The GitHub repository | The editor's **Publish** button, or `git push` |
| Editor on a workstation (optional) | `python -m recipebox serve` on any machine with a clone | — |

## 🎯 Why It's Split

* **Visitors get a free, fast, always-up site.** GitHub Pages serves static files from a CDN with the custom domain and HTTPS, and never sleeps.
* **Nothing on the public site can change a recipe.** It has no login and no server code, and none of the editor's secrets are there.
* **The editor fits the Free tier.** Only the admin uses it, so F1's daily CPU quota and cold starts don't matter. F1 can't serve a custom domain, which is fine for an admin address.
* **Git is the database.** It provides history and backups. The App Service disk is only a working copy, so the editor can be rebuilt at any time.
* **The homelab isn't exposed.** Editing from anywhere doesn't need a route through the [reverse proxy](reverse-proxy.md) into the home network.

The full design reasoning, including the alternatives considered, is in the repository's [architecture.md](https://github.com/t3knoid/recipepicker/blob/main/docs/architecture.md).

## 🔐 Identity and Secrets

| Item | Where it lives | Notes |
|---|---|---|
| Admin login | App setting `RECIPEBOX_ADMIN_PASSWORD_HASH` (scrypt hash), optionally [Microsoft Entra ID](microsoft_entra_id.md) | The default `admin`/`admin` login is off on Azure. |
| Session signing key, API token | App settings `RECIPEBOX_SECRET_KEY`, `RECIPEBOX_API_TOKEN` | Different values from any workstation `.env`. |
| GitHub token for Publish | App setting `RECIPEBOX_GITHUB_TOKEN` | Fine-grained, this repo only, *Contents: Read and write*. Has an expiry: see [Rotate Recipe Picker GitHub Token Runbook](rotate_recipe_picker_github_token_runbook.md). |
| Deployment identity | [Application Registration](application_registration.md) `recipebox-deploy` + [Service Principal](service_principal.md) | OIDC federated credential; Contributor on the one web app. |
| GitHub repository variables | `RECIPEBOX_TITLE`, `RECIPEBOX_EDITOR_URL`, `AZURE_*` | Identifiers only, no secrets. |

## 🏃 Runbooks

| Runbook | Description |
|---|---|
| **[Deploy Recipe Picker Editor to Azure App Service Runbook](deploy_recipe_picker_editor_to_azure_app_service_runbook.md)** | Step-by-step instructions to deploy or rebuild the editor. |
| **[Rotate Recipe Picker GitHub Token Runbook](rotate_recipe_picker_github_token_runbook.md)** | Replace the GitHub token before or after it expires. |
| **[Azure App Service Troubleshooting Runbook](azure_app_service_troubleshooting_runbook.md)** | The editor won't start, is slow, or has stopped. |

Day-to-day use (adding recipes, drafts, Publish, Sync from GitHub) is covered in the repository's [editing.md](https://github.com/t3knoid/recipepicker/blob/main/docs/editing.md).

## 📘 Related Pages

* **[Azure App Service](azure_app_service.md)** — the platform the editor runs on, and its free-tier limits.
* **[GitHub](github.md)** — the repository and the Pages and Azure workflows.
* **[Cloudflare](cloudflare.md)** — DNS for `recipepicker.refol.us`.
* **[Microsoft Entra ID](microsoft_entra_id.md)** — the deployment identity, and optional admin sign-in.

### Repository Documentation

* [README](https://github.com/t3knoid/recipepicker#readme)
* [Architecture](https://github.com/t3knoid/recipepicker/blob/main/docs/architecture.md)
* [Deployment](https://github.com/t3knoid/recipepicker/blob/main/docs/deploy.md)
* [Admin login](https://github.com/t3knoid/recipepicker/blob/main/docs/authentication.md)

## ✅ Summary

Recipe Picker is a static site on GitHub Pages with its editor on Azure App Service's Free tier. Recipes live in Git, so both halves can be rebuilt from the repository at any time.
