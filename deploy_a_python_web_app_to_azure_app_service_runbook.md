---
title: "Deploy a Python Web App to Azure App Service Runbook"
---

# 🏃 Deploy a Python Web App to Azure App Service Runbook

This runbook provides **step-by-step instructions to create a Free (F1) web app on [Azure App Service](azure_app_service.md) and deploy a Python web app to it by hand**. Use it for a new app, or to check a setup before automating deploys with the [Configure GitHub Actions Deployment to Azure App Service Runbook](configure_github_actions_deployment_to_azure_app_service_runbook.md).

**Related Documentation:**
👉 See **[Azure App Service](azure_app_service.md)** for the concepts and the free-tier limits.

## 1️⃣ Preconditions

* An Azure subscription with a **budget alert** set (**Cost Management → Budgets**).
* The Azure CLI on your workstation or [WSL2](wsl2.md) control node (`az version` works).
* The app:
  * has a `requirements.txt` at the top of its folder;
  * listens on `0.0.0.0` port **8000**;
  * reads its settings from environment variables;
  * keeps any data it must keep under `/home`.
* A globally unique app name. It becomes `https://<app-name>.azurewebsites.net`.

## 2️⃣ Sign In and Set Names

{% raw %}
```bash
az login
az account show --query "{name:name, id:id}" -o table     # check it's the right subscription

APP=<app-name>                # e.g. recipepicker-editor
RG=rg-<app-name>
PLAN=plan-<app-name>-f1
LOCATION=eastus
```
{% endraw %}

> ⚡ **Important:** Use one resource group per app. Removing the app later is then a single `az group delete`.

## 3️⃣ Create the Plan and the Web App

{% raw %}
```bash
az group create --name $RG --location $LOCATION
az appservice plan create --resource-group $RG --name $PLAN --is-linux --sku F1
az webapp create --resource-group $RG --plan $PLAN --name $APP --runtime "PYTHON:3.12"
az webapp update --resource-group $RG --name $APP --https-only true
```
{% endraw %}

* `az webapp list-runtimes --os linux` lists the runtime strings.
* `--https-only true` redirects plain HTTP to HTTPS.

## 4️⃣ Set the Startup Command

Without a startup command, App Service looks for a Django or Flask app it knows how to start. Anything else needs an explicit command:

{% raw %}
```bash
az webapp config set --resource-group $RG --name $APP \
  --startup-file "[startup command]"
```
{% endraw %}

| App type | Example startup command |
|---|---|
| FastAPI / ASGI | `gunicorn -w 2 -k uvicorn.workers.UvicornWorker main:app` |
| Flask | `gunicorn -w 2 app:app` |
| App with its own launcher | `python -m [package] serve --host 0.0.0.0 --port 8000` |

> ⚡ **Note:** Keep it to one or two workers on F1. Use one if the app keeps state in memory, such as login rate limits.

## 5️⃣ Set the App Settings

App settings become environment variables. Set them all in one call, because every change restarts the app:

{% raw %}
```bash
az webapp config appsettings set --resource-group $RG --name $APP --settings \
  SCM_DO_BUILD_DURING_DEPLOYMENT=true \
  [SETTING_NAME]=<value> \
  [SECRET_NAME]='<value with $ characters>'
```
{% endraw %}

* `SCM_DO_BUILD_DURING_DEPLOYMENT=true` makes Oryx install `requirements.txt` during the deploy.
* Quote values containing `$` with single quotes.
* Generate random secrets with `python -c "import secrets; print(secrets.token_urlsafe(32))"`.

> ⚡ **Important:** Secrets go in app settings (or Key Vault references), never in the code or the repository.

## 6️⃣ Deploy the Code

Zip the app folder and deploy it:

{% raw %}
```bash
cd [app folder]
zip -qr ../app.zip . -x "*/__pycache__/*" ".venv/*" ".git/*" ".env"
az webapp deploy --resource-group $RG --name $APP --src-path ../app.zip --type zip
```
{% endraw %}

Oryx installs the requirements, which takes a minute or two.

> ⚡ **Important:** Leave `.env` and other local secret files out of the zip.

## 7️⃣ Post-Deployment Validation

### 🌐 Functional Validation

1. Open `https://<app-name>.azurewebsites.net`. The first request is slow: that's the cold start.
2. Check the app's own pages, e.g. its login page or health endpoint.

### 🔎 Log Validation

{% raw %}
```bash
az webapp log config --resource-group $RG --name $APP --docker-container-logging filesystem
az webapp log tail --resource-group $RG --name $APP
```
{% endraw %}

The log should show the startup command running, with no `ModuleNotFoundError` or port errors.

### 🧩 Settings Validation

{% raw %}
```bash
az webapp config appsettings list --resource-group $RG --name $APP --query "[].name" -o tsv
```
{% endraw %}

This lists setting **names** only, so secrets aren't printed.

## 8️⃣ Removal

{% raw %}
```bash
az group delete --name $RG --yes --no-wait
```
{% endraw %}

### ✅ Notes

* Automate later deploys with the [Configure GitHub Actions Deployment to Azure App Service Runbook](configure_github_actions_deployment_to_azure_app_service_runbook.md).
* If the app doesn't start, see the [Azure App Service Troubleshooting Runbook](azure_app_service_troubleshooting_runbook.md).
* Write data only under `/home`. Anything else is lost on restart.
