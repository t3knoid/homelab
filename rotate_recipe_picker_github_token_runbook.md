---
title: "Rotate Recipe Picker GitHub Token Runbook"
---

# 🔐 Rotate Recipe Picker GitHub Token Runbook

**Purpose:** The [Recipe Picker](recipe_picker.md) editor on [Azure App Service](azure_app_service.md) publishes recipes with a fine-grained GitHub personal access token. The token has an expiry date. Replace it before then, or right away if it may have leaked.

**Related Documentation:**
👉 See **[Deploy Recipe Picker Editor to Azure App Service Runbook](deploy_recipe_picker_editor_to_azure_app_service_runbook.md)** for how the token is used.

## 1. Preconditions

* Admin access to the `t3knoid/recipepicker` GitHub repository.
* Azure CLI signed in, with `APP` and `RG` set:

{% raw %}
```bash
APP=<app-name>
RG=rg-recipepicker
```
{% endraw %}

## 2. Why This Rotation Is Required

Fine-grained tokens expire. After expiry, the editor can't publish or sync. Symptoms:

* the Publish page shows **"GitHub rejected the token (RECIPEBOX_GITHUB_TOKEN). It may have expired or been revoked."**;
* the log shows `Sync from GitHub failed` at startup.

Recipes saved in the editor are **not** lost. They stay in `/home/data/recipes` and can be published once the new token is in place.

## 3. Create the New Token

On GitHub: **Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token**:

* **Name:** `recipepicker-editor-publish-<yyyy-mm>`
* **Repository access:** *Only select repositories* → `t3knoid/recipepicker`
* **Permissions:** *Contents: Read and write*. Nothing else.
* **Expiration:** a new date. Add a reminder a week before it.

Copy the token. GitHub won't show it again.

## 4. Update the App Setting

{% raw %}
```bash
az webapp config appsettings set --resource-group $RG --name $APP \
  --settings RECIPEBOX_GITHUB_TOKEN=<new token>
```
{% endraw %}

The app restarts and syncs from GitHub with the new token.

> ⚡ **Important:** Paste the token only into this command or the portal (**Settings → Environment variables**). Don't save it in a file or in shell history you keep.

## 5. Post-Rotation Validation

### 🌐 Functional Validation

1. Open `https://<app-name>.azurewebsites.net/publish/`. The rejected-token error is gone.
2. Click **Sync from GitHub**. It reports that everything is up to date, or lists updated recipes.
3. If recipes were waiting, publish them, and check that a new commit appears in the repository.

### 🔎 Log Validation

{% raw %}
```bash
az webapp log tail --resource-group $RG --name $APP
```
{% endraw %}

Look for `Synced from GitHub` with no `failed`.

## 6. Revoke the Old Token

On GitHub, **Fine-grained tokens** → the old token → **Delete**.

## 7. Troubleshooting

* **"isn't allowed to do that"** — the token lacks *Contents: Read and write*, or doesn't include the repository.
* **"couldn't find t3knoid/recipepicker"** — the repository isn't selected under *Repository access*, or `RECIPEBOX_GITHUB_REPO` has a typo.
* **Still the old error** — the setting didn't save, or the app hasn't restarted: `az webapp restart --resource-group $RG --name $APP`.

## 8. Summary

Create a new fine-grained token for the one repository, update `RECIPEBOX_GITHUB_TOKEN`, check that Publish and Sync work, then delete the old token.
