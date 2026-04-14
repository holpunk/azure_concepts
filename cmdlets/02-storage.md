# AZ-104 Cmdlets: Storage

This guide provides snippets for managing Storage Accounts, Containers, Blobs, and File Shares.

## 1. Storage Account Management

### 📦 Create a Storage Account
Provision a new storage account with specific SKU and Region.

**Azure CLI**
```bash
az storage account create \
  --name "mystorageacct" \
  --resource-group "MyRG" \
  --location "eastus" \
  --sku "Standard_LRS" \
  --kind "StorageV2"
```

**PowerShell**
```powershell
New-AzStorageAccount \
  -ResourceGroupName "MyRG" \
  -Name "mystorageacct" \
  -Location "EastUS" \
  -SkuName "Standard_LRS" \
  -Kind "StorageV2"
```

### 🔑 Retrieve Access Keys
Keys are needed for manual configuration or third-party tools.

**Azure CLI**
```bash
az storage account keys list --account-name "mystorageacct" --resource-group "MyRG"
```

**PowerShell**
```powershell
Get-AzStorageAccountKey -ResourceGroupName "MyRG" -AccountName "mystorageacct"
```

---

## 2. Blob Containers & Blobs

### 📂 Create a Container
Logical grouping for your blobs.

**Azure CLI**
```bash
az storage container create \
  --name "backups" \
  --account-name "mystorageacct"
```

**PowerShell**
```powershell
$ctx = (Get-AzStorageAccount -ResourceGroupName "MyRG" -Name "mystorageacct").Context
New-AzStorageContainer -Name "backups" -Context $ctx
```

### ⬆️ Upload a Blob
Transfer local files to Azure Storage.

**Azure CLI**
```bash
az storage blob upload \
  --account-name "mystorageacct" \
  --container-name "backups" \
  --name "db_backup.sql" \
  --file "./db_backup.sql"
```

**PowerShell**
```powershell
Set-AzStorageBlobContent \
  -File "./db_backup.sql" \
  -Container "backups" \
  -Blob "db_backup.sql" \
  -Context $ctx
```

---

## 3. Azure File Shares

### ☁️ Create a File Share
A managed SMB share for your cloud or hybrid workloads.

**Azure CLI**
```bash
az storage share create \
  --name "shared-logs" \
  --account-name "mystorageacct"
```

**PowerShell**
```powershell
New-AzStorageShare -Name "shared-logs" -Context $ctx
```

### 🎫 Generate SAS Token
Shared Access Signature for granular, time-limited access.

**Azure CLI**
```bash
az storage share generate-sas \
  --name "shared-logs" \
  --account-name "mystorageacct" \
  --permissions "rl" \
  --expiry "2026-12-31T23:59:59Z"
```

**PowerShell**
```powershell
New-AzStorageShareSASToken \
  -Share "shared-logs" \
  -Permission "rl" \
  -ExpiryTime "2026-12-31T23:59:59Z" \
  -Context $ctx
```

---

## 4. Security & Compliance

### 🔒 Enforce HTTPS Only
Ensure all traffic to storage is encrypted in transit.

**Azure CLI**
```bash
az storage account update --name "mystorageacct" --https-only true
```

**PowerShell**
```powershell
Set-AzStorageAccount -ResourceGroupName "MyRG" -Name "mystorageacct" -EnableHttpsTrafficOnly $true
```
