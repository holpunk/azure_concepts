# AZ-104 Cmdlets: Monitoring and Backup

Configuration for Recovery Services Vaults, Log Analytics, and Alerts.

## 1. Backup & Recovery

### 🛡️ Create Recovery Services Vault
The central hub for managing your cloud and on-premises backups.

**Azure CLI**
```bash
az resource create \
  --resource-group "MyRG" \
  --resource-type "Microsoft.RecoveryServices/vaults" \
  --name "BackupsVault" \
  -l "eastus"
```

**PowerShell**
```powershell
New-AzRecoveryServicesVault \
  -Name "BackupsVault" \
  -ResourceGroupName "MyRG" \
  -Location "EastUS"
```

### 🔁 Protection for VM
Enable automated backup for an existing Virtual Machine.

**Azure CLI**
```bash
az backup protection enable-for-vm \
  --resource-group "MyRG" \
  --vault-name "BackupsVault" \
  --vm "AppServer-01" \
  --policy-name "DefaultPolicy"
```

**PowerShell**
```powershell
$vault = Get-AzRecoveryServicesVault -Name "BackupsVault"
$policy = Get-AzRecoveryServicesBackupProtectionPolicy -VaultId $vault.Id | Where-Object { $_.Name -eq "DefaultPolicy" }

Enable-AzRecoveryServicesBackupProtection \
  -ResourceGroupName "MyRG" \
  -Name "AppServer-01" \
  -Policy $policy
```

---

## 2. Log Analytics

### 📊 Create Workspace
Store and analyze log data from all your Azure resources.

**Azure CLI**
```bash
az monitor log-analytics workspace create \
  --resource-group "MyRG" \
  --workspace-name "MainLogs"
```

**PowerShell**
```powershell
New-AzOperationalInsightsWorkspace \
  -ResourceGroupName "MyRG" \
  -Name "MainLogs" \
  -Location "EastUS"
```

---

## 3. Alerts & Action Groups

### 🔔 Create Action Group (Email)
Define who gets notified when an alert triggers.

**Azure CLI**
```bash
az monitor action-group create \
  --name "AdminAlerts" \
  --resource-group "MyRG" \
  --action email "AlertAdmin" "admin@corp.com"
```

**PowerShell**
```powershell
$receiver = New-AzActionGroupReceiver -Name "AlertAdmin" -EmailAddress "admin@corp.com"

Set-AzActionGroup \
  -Name "AdminAlerts" \
  -ResourceGroupName "MyRG" \
  -ShortName "Alerts" \
  -Receiver $receiver
```

---

## 4. Troubleshooting & Health

### 🏥 Check Resource Health
Query the provisioning state of a resource.

**Azure CLI**
```bash
az resource show --ids "<resource-id>" --query "properties.provisioningState"
```

**PowerShell**
```powershell
(Get-AzResource -ResourceId "<resource-id>").Properties.ProvisioningState
```

### 🔍 Find Failed Resources
Quickly audit your subscription for any failed deployments.

**Azure CLI**
```bash
az resource list --query "[?provisioningState=='Failed']" --output table
```

**PowerShell**
```powershell
Get-AzResource | Where-Object { $_.ProvisioningState -eq "Failed" } | Select-Object Name, ResourceType, ResourceGroupName
```
