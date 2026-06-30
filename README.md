# Azure Infrastructure-as-Code (Bicep)

Provisions the cloud infrastructure for a .NET web app on Azure using **Bicep** — declarative,
repeatable, version-controlled infrastructure.

## What it creates
- **App Service Plan** (Linux, B1)
- **Web App** configured for .NET 9 with a SQL connection string
- **Azure SQL Server + Database** (Basic tier)
- A firewall rule allowing Azure services to reach the database

## Deploy it
```bash
az group create --name rg-saurav-demo --location eastus

az deployment group create \
  --resource-group rg-saurav-demo \
  --template-file main.bicep \
  --parameters main.parameters.json \
  --parameters sqlAdminPassword='<your-strong-password>'
```
Outputs the web app URL and SQL FQDN on completion.

## What this demonstrates
Infrastructure-as-Code with Bicep, secure parameters (`@secure()`), resource dependencies,
and outputs — the modern way to manage cloud environments instead of clicking in the portal.

> Note: `main.parameters.json` contains a placeholder password — never commit real secrets.
> In CI, pass the password from a secret store (GitHub Secrets / Azure Key Vault).
