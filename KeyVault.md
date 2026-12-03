# Azure Key Vault Guide — YETI Startup 06

## What Is Azure Key Vault?

[Azure Key Vault](https://learn.microsoft.com/azure/key-vault/general/overview) is a managed Azure service for securely storing secrets, keys, and certificates. A secret can be a database password, API key, connection string, or signing value. Key Vault keeps those values outside source code and provides access through Azure identity and authorization.

**Workshop rule:** Do not create, commit, upload, or share `.env` files. Store secrets only in Azure Key Vault. Never put a secret in GitHub Issues, Pull Requests, commits, screenshots, or chat.

> A browser PWA must never read Key Vault directly. Anything sent to a browser is public. Only a trusted backend or Azure workload identity may retrieve secrets from Key Vault.

## Prerequisites

- You are signed in with your assigned YETI account. See [Login.md](Login.md).
- Azure CLI is installed.
- Your active subscription is the workshop subscription.
- You are working only in `RG-YETI-Startup-06`.
- Your team has a globally unique Key Vault name. Key Vault names are shared across all Azure customers.

## 1. Select Your Startup Resource Group

### macOS/Linux terminal

```bash
az account set --subscription "220f1d9c-c9fc-4c70-b50b-28b90b27cb7a"
RESOURCE_GROUP="RG-YETI-Startup-06"
LOCATION="germanywestcentral"
KEY_VAULT_NAME="kv-yeti-startup-06-UNIQUE-SUFFIX"
```

Replace `UNIQUE-SUFFIX` with a short unique lowercase value, for example `team01a`.

### Windows PowerShell

```powershell
az account set --subscription "220f1d9c-c9fc-4c70-b50b-28b90b27cb7a"
$ResourceGroup = "RG-YETI-Startup-06"
$Location = "germanywestcentral"
$KeyVaultName = "kv-yeti-startup-06-UNIQUE-SUFFIX"
```

## 2. Create the Key Vault

Create an RBAC-enabled Key Vault. RBAC is the recommended authorization model for new vaults.

### macOS/Linux terminal

```bash
az keyvault create \
  --name "$KEY_VAULT_NAME" \
  --resource-group "$RESOURCE_GROUP" \
  --location "$LOCATION" \
  --enable-rbac-authorization true
```

### Windows PowerShell

```powershell
az keyvault create `
  --name $KeyVaultName `
  --resource-group $ResourceGroup `
  --location $Location `
  --enable-rbac-authorization true
```

Verify that the vault is in your own resource group:

```bash
az keyvault show --name "YOUR-KEY-VAULT-NAME" --query "{name:name,resourceGroup:resourceGroup,rbac:properties.enableRbacAuthorization}" --output table
```

## 3. Request Data-Plane Access

Creating a vault and reading secrets are separate permissions. The Contributor role lets the team create the vault, but it does **not** grant permission to read or write secret values.

Ask the workshop instructor to grant the relevant startup security group the **Key Vault Secrets Officer** role at the scope of that startup's Key Vault. The deployed backend workload should receive only the narrower **Key Vault Secrets User** role.

Do not grant broad roles such as Owner to solve a secret-access problem.

## 4. Store a Secret Safely

After the instructor has granted secret access, add values interactively. Use descriptive secret names such as `DATABASE-URL`, `API-KEY`, or `JWT-SIGNING-KEY`.

### macOS/Linux terminal

```bash
read -rsp "Enter the secret value: " SECRET_VALUE; echo
az keyvault secret set \
  --vault-name "$KEY_VAULT_NAME" \
  --name "DATABASE-URL" \
  --value "$SECRET_VALUE"
unset SECRET_VALUE
```

### Windows PowerShell

```powershell
$SecretValue = Read-Host "Enter the secret value"
az keyvault secret set `
  --vault-name $KeyVaultName `
  --name "DATABASE-URL" `
  --value $SecretValue
Remove-Variable SecretValue
```

Use the Windows terminal privately. Do not paste secret values into source files, `.env` files, or the GitHub website.

## 5. Verify Metadata Without Printing Secret Values

```bash
az keyvault secret list --vault-name "YOUR-KEY-VAULT-NAME" --query "[].{name:name,enabled:attributes.enabled}" --output table
```

Do not use `az keyvault secret show` in a shared terminal or record its output in screenshots, logs, or documentation.

## Application Design Rule

1. The PWA calls the backend over HTTPS.
2. The backend uses a managed identity to read only the required Key Vault secrets.
3. The backend keeps secrets in memory only for as long as needed and never returns them to the PWA.
4. Source code contains secret **names** only, never secret values.
5. `.env`, `.env.local`, and similar secret files must not be created or committed.

For local development, request a workshop-approved Key Vault access method from the instructor rather than copying production secrets into local files.
