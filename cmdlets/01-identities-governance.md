# AZ-104 Cmdlets: Identity and Governance

This guide provides situational scripts for managing identities and governance. Each scenario includes both **Azure CLI** and **PowerShell** snippets.

## 1. Resource Groups & Management

### 🟢 Create a Resource Group
Use this when initiating a new project or environment.

**Azure CLI**
```bash
az group create --name "MyRG" --location "eastus"
```

**PowerShell**
```powershell
New-AzResourceGroup -Name "MyRG" -Location "EastUS"
```

### 🔴 Delete a Resource Group
Removes the RG and all nested resources immediately.

**Azure CLI**
```bash
az group delete --name "MyRG" --yes --no-wait
```

**PowerShell**
```powershell
Remove-AzResourceGroup -Name "MyRG" -Force
```

---

## 2. Microsoft Entra ID (Users & Groups)

### 👤 Create a New User
Provision a standard user account.

**Azure CLI**
```bash
az ad user create \
  --display-name "Jane Smith" \
  --password "TempPass123!" \
  --user-principal-name "jane@domain.com"
```

**PowerShell**
```powershell
$passwordProfile = New-Object -TypeName Microsoft.Graph.PowerShell.Models.MicrosoftGraphPasswordProfile
$passwordProfile.Password = "TempPass123!"

New-MgUser \
  -DisplayName "Jane Smith" \
  -PasswordProfile $passwordProfile \
  -UserPrincipalName "jane@domain.com" \
  -AccountEnabled
```

### 👥 Manage Groups & Members
Create a security group and add members.

**Azure CLI**
```bash
# Create Group
az ad group create --display-name "DevTeam" --mail-nickname "devteam"

# Add Member
az ad group member add --group "DevTeam" --member-id "<user-id>"
```

**PowerShell**
```powershell
# Create Group
New-MgGroup -DisplayName "DevTeam" -MailNickname "devteam" -SecurityEnabled -MailEnabled:$false

# Add Member
New-MgGroupMember -GroupId "<group-id>" -DirectoryObjectId "<user-id>"
```

---

## 3. RBAC (Access Control)

### 🔑 Assign "Reader" Role
Assign read-only access at the Resource Group scope.

**Azure CLI**
```bash
az role assignment create \
  --assignee "user@domain.com" \
  --role "Reader" \
  --resource-group "MyRG"
```

**PowerShell**
```powershell
New-AzRoleAssignment \
  -SignInName "user@domain.com" \
  -RoleDefinitionName "Reader" \
  -ResourceGroupName "MyRG"
```

### 📋 List Assignments
Audit who has access to a specific scope.

**Azure CLI**
```bash
az role assignment list --resource-group "MyRG" --output table
```

**PowerShell**
```powershell
Get-AzRoleAssignment -ResourceGroupName "MyRG" | Select-Object DisplayName, RoleDefinitionName, Scope
```

---

## 4. Azure Policy & Locks

### 🛡️ Apply a Resource Lock
Prevent accidental deletion of critical infrastructure.

**Azure CLI**
```bash
az lock create \
  --name "PreventDeleteLock" \
  --lock-type "CanNotDelete" \
  --resource-group "MyRG"
```

**PowerShell**
```powershell
New-AzResourceLock \
  -LockName "PreventDeleteLock" \
  -LockLevel "CanNotDelete" \
  -ResourceGroupName "MyRG"
```

---

## 5. Resource Tagging

### 🏷️ Add or Update Tags
Tags are used for billing, automation, and organization.

**Azure CLI**
```bash
az tag create --resource-id "<id>" --tags Department=IT Environment=Prod
```

**PowerShell**
```powershell
Update-AzTag -ResourceId "<id>" -Tag @{ Department="IT"; Environment="Prod" } -Operation Merge
```
