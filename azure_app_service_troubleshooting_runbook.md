---
title: "Azure App Service Troubleshooting Runbook"
---

# 🏃 Azure App Service Troubleshooting Runbook

This runbook provides **step-by-step instructions to find out why a web app on [Azure App Service](azure_app_service.md) won't start, is slow, or has stopped**. It applies to any app on the platform, including the [Recipe Picker](recipe_picker.md) editor.

{% raw %}
```bash
APP=<app-name>
RG=<resource-group>
```
{% endraw %}

## 1️⃣ Check the App's State

{% raw %}
```bash
az webapp show --resource-group $RG --name $APP --query "{state:state, host:defaultHostName}" -o table
```
{% endraw %}

* **`Running`** — go to step 2.
* **`Stopped`** — someone stopped it, or the Free tier's daily CPU quota ran out. Check **Quotas** on the app's page in the portal. A quota stop ends at the daily reset. Otherwise: `az webapp start --resource-group $RG --name $APP`.

## 2️⃣ Read the Logs

{% raw %}
```bash
az webapp log config --resource-group $RG --name $APP --docker-container-logging filesystem
az webapp log tail --resource-group $RG --name $APP
```
{% endraw %}

To keep a copy: `az webapp log download --resource-group $RG --name $APP --log-file logs.zip`.

> ⚡ **Note:** In the portal, **Diagnose and solve problems → Availability and Performance** explains failed starts in plain language.

## 3️⃣ Match the Symptom

| Symptom | Likely cause | Fix |
|---|---|---|
| "Application Error" right after a deploy | The startup command failed | Check the log for the error and the startup command (`az webapp config show --resource-group $RG --name $APP --query appCommandLine`). |
| `ModuleNotFoundError` in the log | Requirements weren't installed | Check that `SCM_DO_BUILD_DURING_DEPLOYMENT=true` is set and `requirements.txt` is in the zip's top folder, then redeploy. |
| Container didn't respond on port 8000 | The app listens on the wrong host or port | Start it on `0.0.0.0` port 8000. |
| First request takes 20+ seconds | Cold start after about 20 idle minutes | Normal on F1. Always On needs B1. |
| App stopped mid-day | 60 CPU-minute daily quota used up | Wait for the reset. Move heavy work off the app, or move to B1. |
| Data gone after a restart | Written outside `/home` | Point the app's data folder at `/home/...`. |
| Login works locally but not on Azure | HTTPS-only cookie, or a login setting is missing | Use the `https://` address. Check the app settings. |
| A setting change didn't take effect | The app hasn't restarted | `az webapp restart --resource-group $RG --name $APP`. |

## 4️⃣ Look Inside the Container

Open `https://<app-name>.scm.azurewebsites.net` → **SSH**, then check:

{% raw %}
```bash
ls -la /home/site/wwwroot      # deployed code
ls -la /home/data              # app data (if used)
env | grep -v -i -E "token|secret|key|hash|password"   # settings, without printing secrets
```
{% endraw %}

## 5️⃣ Recipe Picker Specifics

| Symptom | Fix |
|---|---|
| "No login method is set up" | `RECIPEBOX_ADMIN_PASSWORD_HASH` or the Entra ID settings are missing or empty. |
| "GitHub rejected the token" | Run the [Rotate Recipe Picker GitHub Token Runbook](rotate_recipe_picker_github_token_runbook.md). |
| "Changed on GitHub since your last sync" when publishing | Click **Sync from GitHub**, check the recipe, publish again. |
| Recipes pushed from a workstation are missing | Click **Publish → Sync from GitHub**, or restart the app. |

### ✅ Notes

* Changing app settings restarts the app, so a restart alone often clears problems that started after a settings change.
* Rebuilding the [Recipe Picker](recipe_picker.md) editor is safe at any time: see the [Deploy Recipe Picker Editor to Azure App Service Runbook](deploy_recipe_picker_editor_to_azure_app_service_runbook.md).
