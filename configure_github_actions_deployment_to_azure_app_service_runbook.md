---
title: "Configure GitHub Actions Deployment to Azure App Service Runbook"
---

# 🔐 Configure GitHub Actions Deployment to Azure App Service Runbook

**Purpose:** Let a GitHub Actions workflow deploy to one [Azure App Service](azure_app_service.md) web app with **OpenID Connect (OIDC)**: no Azure password, client secret or publish profile is stored in GitHub. You do this once per app.

**Related Documentation:**
👉 See **[Application Registration](application_registration.md)** and **[Service Principal](service_principal.md)** for how these identities work in [Microsoft Entra ID](microsoft_entra_id.md).

## 1. Preconditions

* The web app exists (see the [Deploy a Python Web App to Azure App Service Runbook](deploy_a_python_web_app_to_azure_app_service_runbook.md)).
* You can create app registrations in the tenant and assign roles on the resource group.
* Admin access to the GitHub repository.
* `$APP` and `$RG` are set as in the deploy runbook.

## 2. How the Trust Works

{% raw %}
```
workflow run in repo <owner>/<repo>, environment <env>
        │  asks GitHub for an OIDC token  (subject: repo:<owner>/<repo>:environment:<env>)
        ▼
Entra ID app registration ── federated credential matches the subject? ──► token for the service principal
        │
        ▼
Service principal ── Contributor on ONE web app ──► deploy
```
{% endraw %}

* The token lasts minutes and only works for runs whose **subject** matches the federated credential, i.e. that repository and GitHub environment.
* The role is scoped to one web app, so the identity can't touch anything else in the subscription.

## 3. Create the Deployment Identity

{% raw %}
```bash
SUB=$(az account show --query id -o tsv)
TENANT=$(az account show --query tenantId -o tsv)
CLIENT=$(az ad app create --display-name github-<app-name>-deploy --query appId -o tsv)
az ad sp create --id $CLIENT

az role assignment create --assignee $CLIENT --role Contributor \
  --scope /subscriptions/$SUB/resourceGroups/$RG/providers/Microsoft.Web/sites/$APP
```
{% endraw %}

> ⚡ **Important:** Scope the role to the web app (`.../sites/$APP`), not the subscription.

## 4. Add the Federated Credential

{% raw %}
```bash
az ad app federated-credential create --id $CLIENT --parameters '{
  "name": "github-[environment]",
  "issuer": "https://token.actions.githubusercontent.com",
  "subject": "repo:[owner]/[repo]:environment:[environment]",
  "audiences": ["api://AzureADTokenExchange"]}'

echo "AZURE_CLIENT_ID=$CLIENT AZURE_TENANT_ID=$TENANT AZURE_SUBSCRIPTION_ID=$SUB"
```
{% endraw %}

* `[environment]` is the GitHub environment the deploy job uses, e.g. `azure-editor`. GitHub creates it on the first run.
* The subject is case-sensitive and must match the repository name exactly.

## 5. Add the GitHub Repository Variables

In the repository, go to **Settings → Secrets and variables → Actions → Variables** and add the values printed above. They're identifiers, not secrets:

| Variable | Value |
|---|---|
| `AZURE_WEBAPP_NAME` | `$APP` |
| `AZURE_CLIENT_ID` | `$CLIENT` |
| `AZURE_TENANT_ID` | `$TENANT` |
| `AZURE_SUBSCRIPTION_ID` | `$SUB` |

## 6. Add the Workflow

The parts that matter:

{% raw %}
```yaml
permissions:
  id-token: write      # lets the job request an OIDC token
  contents: read

jobs:
  deploy:
    if: vars.AZURE_WEBAPP_NAME != ''
    runs-on: ubuntu-latest
    environment: [environment]         # must match the federated credential's subject
    steps:
      - uses: actions/checkout@v7
      # ... set up Python, run the tests, build app.zip ...
      - uses: azure/login@v3
        with:
          client-id: ${{ vars.AZURE_CLIENT_ID }}
          tenant-id: ${{ vars.AZURE_TENANT_ID }}
          subscription-id: ${{ vars.AZURE_SUBSCRIPTION_ID }}
      - uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ vars.AZURE_WEBAPP_NAME }}
          package: app.zip
```
{% endraw %}

A complete example is `.github/workflows/azure-editor.yml` in the [recipepicker repository](https://github.com/t3knoid/recipepicker/blob/main/.github/workflows/azure-editor.yml).

## 7. Post-Configuration Validation

### 🔎 Identity Validation

{% raw %}
```bash
az role assignment list --assignee $CLIENT --all -o table          # one Contributor role, on the web app
az ad app federated-credential list --id $CLIENT -o table          # subject matches repo + environment
```
{% endraw %}

### 🌐 Functional Validation

1. Run the workflow from the **Actions** tab (**Run workflow**).
2. The **azure/login** step reports a successful login, and the deploy step finishes.
3. The app shows the new version.

## 8. Troubleshooting

* **`AADSTS70021: No matching federated identity record found`** — the subject doesn't match. Check the owner and repo name (case-sensitive) and the `environment:` name in the workflow.
* **`AuthorizationFailed` during deploy** — the role assignment is missing or scoped to a different app or resource group. Role assignments can take a few minutes to apply.
* **The job is skipped** — `AZURE_WEBAPP_NAME` isn't set, so the `if:` condition is false.
* **`Unable to get ACTIONS_ID_TOKEN_REQUEST_URL`** — the workflow is missing `permissions: id-token: write`.

## 9. Summary

One app registration, one service principal with Contributor on one web app, and one federated credential tied to one repository environment. GitHub stores only identifiers, and nothing needs rotating.
