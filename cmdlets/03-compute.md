# AZ-104 Cmdlets: Compute

Managing Virtual Machines, Availability Sets, Scale Sets, and Extensions.

## 1. Virtual Machines (VM)

### 💻 Create a VM
Quickly provision a VM with randomized SSH keys for Linux.

**Azure CLI**
```bash
az vm create \
  --resource-group "MyRG" \
  --name "AppServer-01" \
  --image "Ubuntu2204" \
  --admin-username "azureuser" \
  --generate-ssh-keys
```

**PowerShell**
```powershell
New-AzVM \
  -ResourceGroupName "MyRG" \
  -Name "AppServer-01" \
  -Location "EastUS" \
  -Image "Ubuntu2204"
```

### 🛑 Deallocate a VM
Stops the VM and releases the hardware to stop all compute-related billing.

**Azure CLI**
```bash
az vm deallocate --resource-group "MyRG" --name "AppServer-01"
```

**PowerShell**
```powershell
Stop-AzVM -ResourceGroupName "MyRG" -Name "AppServer-01" -Force
```

---

## 2. VM Scale Sets (VMSS)

### 📈 Create a Scale Set
Automatically scale your application based on load or a schedule.

**Azure CLI**
```bash
az vmss create \
  --resource-group "MyRG" \
  --name "WebScaleSet" \
  --image "Ubuntu2204" \
  --instance-count 2 \
  --upgrade-policy-mode Automatic
```

**PowerShell**
```powershell
New-AzVmss \
  -ResourceGroupName "MyRG" \
  -VMScaleSetName "WebScaleSet" \
  -Location "EastUS" \
  -InstanceCount 2
```

### 🔧 Scale Manually
Adjust the count of instances in a scale set.

**Azure CLI**
```bash
az vmss scale --resource-group "MyRG" --name "WebScaleSet" --new-capacity 5
```

**PowerShell**
```powershell
Update-AzVmss -ResourceGroupName "MyRG" -VMScaleSetName "WebScaleSet" -SkuCapacity 5
```

---

## 3. Extensions & Diagnostics

### 📜 Run Custom Script Extension
Execute a script after the VM is provisioned (e.g., to install a web server).

**Azure CLI**
```bash
az vm extension set \
  --resource-group "MyRG" \
  --vm-name "AppServer-01" \
  --name "CustomScript" \
  --publisher "Microsoft.Azure.Extensions" \
  --settings '{"commandToExecute": "apt-get update && apt-get install apache2 -y"}'
```

**PowerShell**
```powershell
Set-AzVMExtension \
  -ResourceGroupName "MyRG" \
  -VMName "AppServer-01" \
  -Name "CustomScript" \
  -Publisher "Microsoft.Azure.Extensions" \
  -ExtensionType "CustomScript" \
  -SettingString '{"commandToExecute": "powershell.exe Install-WindowsFeature Web-Server"}'
```

---

## 4. Container Instances (ACI)

### 🐋 Create a Container Instance
Run Docker containers without worrying about VM management.

**Azure CLI**
```bash
az container create \
  --resource-group "MyRG" \
  --name "hello-world" \
  --image "mcr.microsoft.com/azuredocs/aci-helloworld" \
  --dns-name-label "demo-app-99" \
  --ports 80
```

**PowerShell**
```powershell
New-AzContainerGroup \
  -ResourceGroupName "MyRG" \
  -Name "hello-world" \
  -Image "mcr.microsoft.com/azuredocs/aci-helloworld" \
  -OsType Linux \
  -Location "EastUS"
```
