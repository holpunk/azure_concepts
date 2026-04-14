# AZ-104 Cmdlets: Networking

Configuration for VNets, Subnets, NSGs, Peering, and Load Balancers.

## 1. Virtual Networks & Subnets

### 🌐 Create VNet with Frontend Subnet
The basic building block for your Azure network.

**Azure CLI**
```bash
az network vnet create \
  --name "MainVNet" \
  --resource-group "MyRG" \
  --address-prefix "10.0.0.0/16" \
  --subnet-name "Frontend" \
  --subnet-prefix "10.0.1.0/24"
```

**PowerShell**
```powershell
New-AzVirtualNetwork \
  -Name "MainVNet" \
  -ResourceGroupName "MyRG" \
  -Location "EastUS" \
  -AddressPrefix "10.0.0.0/16" \
  -Subnet (New-AzVirtualNetworkSubnetConfig -Name "Frontend" -AddressPrefix "10.0.1.0/24")
```

---

## 2. Network Security Groups (NSG)

### 🛡️ Create NSG and Allow HTTPS
Filters traffic to and from resources in an Azure VNet.

**Azure CLI**
```bash
# Create NSG
az network nsg create --name "WebNSG" --resource-group "MyRG"

# Create Rule (Priority 100)
az network nsg rule create \
  --nsg-name "WebNSG" \
  --resource-group "MyRG" \
  --name "AllowHTTPS" \
  --priority 100 \
  --destination-port-ranges 443 \
  --access Allow \
  --protocol Tcp
```

**PowerShell**
```powershell
$rule = New-AzNetworkSecurityRuleConfig \
  -Name "AllowHTTPS" \
  -Protocol Tcp \
  -Direction Inbound \
  -Priority 100 \
  -Access Allow \
  -SourceAddressPrefix "*" \
  -SourcePortRange "*" \
  -DestinationAddressPrefix "*" \
  -DestinationPortRange 443

New-AzNetworkSecurityGroup \
  -Name "WebNSG" \
  -ResourceGroupName "MyRG" \
  -Location "EastUS" \
  -SecurityRules $rule
```

---

## 3. VNet Peering

### 🤝 Peer Hub to Spoke
Connect two VNets using the private Microsoft backbone.

**Azure CLI**
```bash
az network vnet peering create \
  --name "HubToSpoke" \
  --resource-group "MyRG" \
  --vnet-name "HubVNet" \
  --remote-vnet "SpokeVNet" \
  --allow-vnet-access
```

**PowerShell**
```powershell
Add-AzVirtualNetworkPeering \
  -Name "HubToSpoke" \
  -VirtualNetwork (Get-AzVirtualNetwork -Name "HubVNet") \
  -RemoteVirtualNetworkId (Get-AzVirtualNetwork -Name "SpokeVNet").Id
```

---

## 4. Load Balancers

### ⚖️ Create Standard Load Balancer
Provides high availability for your backend VMs.

**Azure CLI**
```bash
az network lb create \
  --name "AppLB" \
  --resource-group "MyRG" \
  --sku Standard \
  --frontend-ip-name "PublicFE" \
  --public-ip-address "LB_PublicIP"
```

**PowerShell**
```powershell
$pip = Get-AzPublicIpAddress -Name "LB_PublicIP" -ResourceGroupName "MyRG"

New-AzLoadBalancer \
  -Name "AppLB" \
  -ResourceGroupName "MyRG" \
  -Location "EastUS" \
  -SkuName "Standard" \
  -FrontendIpConfiguration (New-AzLoadBalancerFrontendIpConfig -Name "PublicFE" -PublicIpAddress $pip)
```

---

## 5. Private DNS

### 📛 Create and Link Private Zone
Internal DNS resolution for resources within a VNet.

**Azure CLI**
```bash
# Create Zone
az network private-dns zone create --name "internal.corp" --resource-group "MyRG"

# Link to VNet
az network private-dns link vnet create \
  --name "vnet-link-01" \
  --resource-group "MyRG" \
  --zone-name "internal.corp" \
  --virtual-network "MainVNet" \
  --registration-enabled true
```

**PowerShell**
```powershell
# Create Zone
New-AzPrivateDnsZone -Name "internal.corp" -ResourceGroupName "MyRG"

# Link to VNet
New-AzPrivateDnsVirtualNetworkLink \
  -Name "vnet-link-01" \
  -ResourceGroupName "MyRG" \
  -ZoneName "internal.corp" \
  -VirtualNetworkId $vnetId \
  -EnableRegistration
```
