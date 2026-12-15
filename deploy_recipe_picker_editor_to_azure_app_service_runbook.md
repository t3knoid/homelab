---
title: "Deploy Recipe Picker Editor to Azure App Service Runbook"
---

# 🏃 Deploy Recipe Picker Editor to Azure App Service Runbook

This runbook provides **step-by-step instructions to deploy or rebuild the [Recipe Picker](recipe_picker.md) editor** (admin login, recipe editor and Publish) on [Azure App Service](azure_app_service.md). The public site on GitHub Pages is not affected.

**Related Documentation:**
👉 Generic steps: **[Deploy a Python Web App to Azure App Service Runbook](deploy_a_python_web_app_to_azure_app_service_runbook.md)** and **[Configure GitHub Actions Deployment to Azure App Service Runbook](configure_github_actions_deployment_to_azure_app_service_runbook.md)**.
👉 Repository guide: [deploy.md](https://github.com/t3knoid/recipepicker/blob/main/docs/deploy.md#editor-on-azure-app-service).

## 1️⃣ Preconditions

* Azure CLI signed in (`az login`) to the homelab subscription.
* A local clone of [t3knoid/recipepicker](https://github.com/t3knoid/recipepicker) with its virtual environment set up (for `hash-password`).
* Admin access to the GitHub repository.

{% raw %}
```bash
APP=<app-name>             # e.g. recipepicker-editor → https://recipepicker-editor.azurewebsites.net
RG=rg-recipepicker
PLAN=plan-recipepicker-f1
```
{% endraw %}

## 2️⃣ Create the Web App

{% raw %}
```bash
az group create --name $RG --location eastus
az appservice plan create --resource-group $RG --name $PLAN --is-linux --sku F1
az webapp create --resource-group $RG --plan $PLAN --name $APP --runtime "PYTHON:3.12"
az webapp update --resource-group $RG --name $APP --https-only true
az webapp config set --resource-group $RG --name $APP \
  --startup-file "python -m recipebox serve --host 0.0.0.0 --port 8000"
```
{% endraw %}

> ⚡ **Important:** The editor must run as **one process**. It keeps login rate limits and the publish lock in memory.

## 3️⃣ Create the GitHub Token

On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**:

* **Name:** `recipepicker-editor-publish`
* **Repository access:** *Only select repositories* → `t3knoid/recipepicker`
* **Permissions:** *Contents: Read and write*. Nothing else.
* **Expiration:** pick a date, and add a reminder to run the [Rotate Recipe Picker GitHub Token Runbook](rotate_recipe_picker_github_token_runbook.md) before it.

## 4️⃣ Generate the Secrets

In the repository folder:

{% raw %}
```bash
python -m recipebox hash-password                               # prints RECIPEBOX_ADMIN_PASSWORD_HASH
python -c "import secrets; print(secrets.token_urlsafe(32))"    # secret key
python -c "import secrets; print(secrets.token_urlsafe(32))"    # API token
```
{% endraw %}

> ⚡ **Important:** Use new values, not the ones in a workstation `.env`. Don't use `--save` here.

## 5️⃣ Set the App Settings

{% raw %}
```bash
az webapp config appsettings set --resource-group $RG --name $APP --settings \
  SCM_DO_BUILD_DURING_DEPLOYMENT=true \
  RECIPEBOX_RECIPES=/home/data/recipes \
  RECIPEBOX_BASE_URL=https://$APP.azurewebsites.net \
  RECIPEBOX_PROXY_HOPS=1 \
  RECIPEBOX_TITLE="Recipe Picker" \
  RECIPEBOX_GITHUB_REPO=t3knoid/recipepicker \
  RECIPEBOX_GITHUB_TOKEN=<token from step 3> \
  RECIPEBOX_SECRET_KEY=<secret key> \
  RECIPEBOX_API_TOKEN=<API token> \
  RECIPEBOX_ADMIN_PASSWORD_HASH='<hash>'
```
{% endraw %}

| Setting | Why |
|---|---|
| `RECIPEBOX_RECIPES=/home/data/recipes` | The working copy of the recipes, on storage that survives restarts. |
| `RECIPEBOX_BASE_URL` | HTTPS-only login cookie, and the Entra ID callback URL. |
| `RECIPEBOX_PROXY_HOPS=1` | The login lockout counts each visitor's real address, not App Service's front end. |
| `RECIPEBOX_GITHUB_REPO`, `RECIPEBOX_GITHUB_TOKEN` | Publish commits through the GitHub API. |

For [Microsoft Entra ID](microsoft_entra_id.md) sign-in, also add the `RECIPEBOX_ENTRA_*` settings, and register `https://<app-name>.azurewebsites.net/auth/entra/callback` as a redirect URI. See [authentication.md](https://github.com/t3knoid/recipepicker/blob/main/docs/authentication.md).

## 6️⃣ Set Up the Deploy Workflow

Follow the [Configure GitHub Actions Deployment to Azure App Service Runbook](configure_github_actions_deployment_to_azure_app_service_runbook.md) with:

* app registration name: `recipebox-deploy`;
* subject: `repo:t3knoid/recipepicker:environment:azure-editor`.

Then add these repository variables (**Settings → Secrets and variables → Actions → Variables**):

| Variable | Value |
|---|---|
| `AZURE_WEBAPP_NAME`, `AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID` | From the OIDC runbook |
| `RECIPEBOX_EDITOR_URL` | `https://<app-name>.azurewebsites.net` (adds **Admin login** to the public site) |

## 7️⃣ Deploy

1. **Actions → Deploy editor to Azure → Run workflow.** Later code changes to `main` deploy automatically.
2. **Actions → Publish recipes → Run workflow**, once, so the public site gets the **Admin login** link.

## 8️⃣ Post-Deployment Validation

### 🌐 Functional Validation

1. Open `https://<app-name>.azurewebsites.net/login/` and log in.
2. Open **Publish**. It should say it's committing to `main` of `t3knoid/recipepicker`.
3. The home page lists the recipes. The first start downloads them all from GitHub, which takes a few seconds.
4. On [recipepicker.refol.us](https://recipepicker.refol.us), the footer has **Admin login** pointing to the editor.

### 🧩 End-to-End Validation

1. Create a test recipe. It's saved as a draft.
2. **Publish** it. A commit appears in the repository, and **Publish recipes** runs.
3. About a minute later the recipe is on the public site. Delete it and publish again to clean up.

### 🔎 Log Validation

{% raw %}
```bash
az webapp log tail --resource-group $RG --name $APP
```
{% endraw %}

Look for `Synced from GitHub: N downloaded`.

### ✅ Notes

* Rebuilding is safe: recipes live in GitHub, and `/home/data/recipes` is only a working copy.
* Recipes pushed from a workstation reach the editor on its next start, or with **Publish → Sync from GitHub**.
* For problems, see the [Azure App Service Troubleshooting Runbook](azure_app_service_troubleshooting_runbook.md).
