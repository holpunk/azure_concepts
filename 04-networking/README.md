# Module 04: Configure and Manage Virtual Networking

Networking is the backbone of Azure. It controls how resources communicate and how they are secured. This module focuses on architectural decisions, performance tuning, and security boundaries.

## 1. Virtual Networks (VNet) & Subnets
### Concept
A private network in the cloud. Subnets allow you to segment the network for better organization and security.
### Example: CLI Creation
```bash
az network vnet create \
  --name "Main-VNet" \
  --resource-group "Network-RG" \
  --address-prefix "10.0.0.0/16" \
  --subnet-name "Frontend" \
  --subnet-prefix "10.0.1.0/24"
```

---

## 2. Network Security Groups (NSG)
### Concept
Filter network traffic to and from Azure resources in a VNet. Contains security rules (Allow/Deny) based on 5-tuple (source, source port, destination, destination port, and protocol).
### Scenarios
- **Scenario**: Secure a web server so it only allows incoming traffic on Port 443 (HTTPS) and blocks everything else.
- **Why it matters**: Basic firewall protection for your VMs. NSGs operate at the NIC or Subnet level.

---

## 3. VNet Peering
### Concept
Connect two VNets together. Traffic stays on the private Microsoft backbone network.
### Scenarios
- **Scenario**: A company has a "Hub" VNet for shared services (like Domain Controllers/Firewalls) and a "Spoke" VNet for specific application workloads.
- **Why it matters**: Zero-latency connectivity between disparate networks without using public internet or gateways (unless Gateway Transit is needed).

---

## 🧱 Architectural & Strategic Concepts

### 1. Hub-and-Spoke Topology
This is the standard enterprise architecture in Azure.
- **Hub**: A central VNet that hosts shared infrastructure like Azure Firewall, VPN Gateway, ExpressRoute, or central Domain Controllers.
- **Spokes**: Independent VNets that host your workloads. They peer with the Hub.
- **Benefit**: Centralized security and cost management. You only pay for one Firewall/Gateway in the Hub.

### 2. Service Tags & ASGs
- **Service Tags**: Instead of managing thousands of IP addresses for Azure services (like `Storage` or `SQL`), you use a Service Tag in your NSG. Azure automatically updates the IP ranges for you.
- **Application Security Groups (ASG)**: Allows you to group VMs (e.g., "WebPool", "DBPool") and apply NSG rules based on those groups rather than IPs.

### 3. Hybrid Connectivity: VPN vs. ExpressRoute
| Feature | Site-to-Site VPN | ExpressRoute |
| :--- | :--- | :--- |
| **Connection** | Public Internet (Encrypted) | Private Dedicated Fiber |
| **Speed** | Up to 10 Gbps (vNG SKU dependent) | Up to 100 Gbps |
| **Reliability** | Variable (Internet) | High (SLA backed) |
| **Best For** | Small offices, prototyping | Large scale data moves, strict compliance |

### 4. Advanced Traffic Management
- **Forced Tunneling**: A UDR that routes all internet-bound traffic (0.0.0.0/0) back to an on-premises appliance or a central firewall for inspection.
- **Custom DNS**: If you have on-premises Active Directory, you must change the VNet DNS settings from `Azure Provided` to `Custom` and point it to your Domain Controllers.

### 5. Troubleshooting with Network Watcher
Crucial tools for the AZ-104 exam:
1. **IP Flow Verify**: Tests if a specific packet (Source/Dest IP/Port) is allowed or denied by an NSG.
2. **Next Hop**: Tells you exactly which route a packet is taking (VNet, Internet, or Virtual Appliance).
3. **NSG Diagnostic**: Helps you understand why a rule is (or isn't) working.
5. **Packet Capture**: Allows you to record packets coming in and out of a VM for deep analysis in tools like Wireshark. Useful for intermittent connectivity issues.

---

## 🧭 Plan Decisions: Load Balancing Options

Selecting a Load Balancer depends on the "Layer" and "Region" of your traffic.

| Service | Layer | Protocol | Best For | Global/Regional |
| :--- | :--- | :--- | :--- | :--- |
| **Azure Load Balancer** | Layer 4 | TCP/UDP | High speed, non-HTTP traffic | Regional |
| **Application Gateway** | Layer 7 | HTTP/HTTPS | WAF, URL Routing, SSL Termination | Regional |
| **Azure Front Door** | Layer 7 | HTTP/HTTPS | Global traffic, Edge caching, WAF | Global |
| **Traffic Manager** | DNS | DNS | Global routing based on health | Global |

**Impact on Decision:**
- **Standard vs Basic Load Balancer SKUs**:
    - **Basic**: Free, but no Availability Zone support and open by default (not recommended for production).
    - **Standard**: Secure by default (requires NSG), supports Availability Zones, and is mandatory for some VM configurations.
- **Application Gateway WAF**: If you need protection against SQL injection or Cross-Site Scripting (OWASP top 10), you must select the **WAF SKU**.

---

## 🎯 Knowledge Check & Interview Preparation

This section covers the "must-know" questions for the AZ-104 exam and professional Azure administration.

### 1. Virtual Networks & IP Addressing
> [!NOTE]
> **Q: Can you change the address space of a VNet after it is created?**
> **A:** Yes, but if the VNet is peered with another VNet, you must first delete the peering, update the address space, and then recreate the peering.

> [!TIP]
> **Q: How many IP addresses does Azure reserve in each subnet?**
> **A:** Five. For a `/24` subnet (256 addresses), only 251 are usable. Azure reserves:
> 1. `.0`: Network address
> 2. `.1`: Default gateway
> 3. `.2/ .3`: Azure DNS mapping (Reserved for DNS)
> 4. `.255`: Network broadcast address

### 2. Network Security Groups (NSG)
| Question | Answer |
| :--- | :--- |
| **What is the default priority range?** | 100 to 4096. Lower numbers have higher priority. |
| **What are the three default inbound rules?** | 1. Allow VNet Inbound, 2. Allow Azure Load Balancer Inbound, 3. Deny All Inbound. |
| **Can an NSG be applied to both a Subnet and a NIC?** | Yes. Inbound traffic is evaluated first by the **Subnet NSG**, then the **NIC NSG**. Outbound is the reverse. |

### 3. VNet Peering & Routing
- **Q: What is "Gateway Transit" in peering?**
  - **Scenario**: You have a Hub VNet with a VPN Gateway and a Spoke VNet with no gateway.
  - **Answer**: Enabling "Use Remote Gateway" on the Spoke and "Allow Gateway Transit" on the Hub allows the Spoke VNet to use the Hub's VPN/ExpressRoute gateway to talk to on-premises.
- **Q: What is a System Route vs. a UDR?**
  - **Answer**: Azure creates System Routes (e.g., local VNet traffic, internet). Users create **User Defined Routes (UDR)** to override them, typically to send traffic through a Network Virtual Appliance (Firewall).

### 4. Load Balancing & Traffic Management
- **Q: Difference between Azure Load Balancer and Application Gateway?**
  - **Answer**: Load Balancer is **Layer 4** (TCP/UDP). It's fast but doesn't understand HTTP headers. Application Gateway is **Layer 7** (HTTP/S) and supports URL-based routing and SSL termination.
- **Q: When would you use Azure Front Door over Traffic Manager?**
  - **Answer**: Use **Front Door** if you need SSL offloading and Layer 7 features (like WAF) at the global edge. Use **Traffic Manager** (DNS-based) if you just need to route users to the closest healthy endpoint without SSL termination at the routing layer.

### 5. Connectivity & Security Features
- **Q: Service Endpoint vs. Private Link?**
  - **Service Endpoint**: Extends your VNet identity to the service (e.g., Storage). Traffic stays on the backbone, but the service still has a public IP.
  - **Private Link**: Injects the service directly into your VNet with a **Private IP**. This is the gold standard for security as it removes public exposure entirely.

### 6. Advanced Network Services (Bastion, Firewall, NAT Gateway)
- **Q: Why use Azure Bastion instead of a Jumpbox with a Public IP?**
  - **Answer**: Bastion provides secure RDP/SSH access over SSL (Port 443) directly in the browser. It eliminates the need to expose VMs to the public internet via Port 3389/22, significantly reducing the attack surface.
- **Q: Azure Firewall vs. NSG?**
  - **Answer**: NSGs are basic Layer 3/4 filters. **Azure Firewall** is a managed, stateful Firewall-as-a-Service that provides Layer 3-7 filtering, FQDN filtering, and threat intelligence-based filtering across multiple VNets and subscriptions.
- **Q: What problem does NAT Gateway solve?**
  - **Answer**: It provides a predictable, scalable outbound IP address for resources in a subnet. It solves "SNAT Port Exhaustion" which can happen when many VMs in a backend subnet try to connect to the same external service simultaneously.

### 💡 Pro-Tips & "Gotchas"
- **Accelerated Networking**: Always enable this for supported VM sizes. It offloads network processing to the hardware (FPGA), drastically reducing latency and Jitter.
- **Application Security Groups (ASG)**: Use ASGs to group VMs by function (e.g., "Web-Servers"). You can then use the ASG name as a Source/Destination in your NSG rules, making rules much easier to read than a list of IP addresses.
- **Public IP SKUs**: You cannot mix Basic and Standard SKUs in a single resource (e.g., a Standard Load Balancer *must* use a Standard Public IP).
- **DNS in Peering**: By default, Azure DNS in one VNet doesn't resolve names in a peered VNet. You must use a **Private DNS Zone** and link it to both VNets.

---

## 🚀 Practical Challenge: Architecture Design
**Scenario**: You are tasked with migrating a web app. It requires:
1. Two VMs in a backend subnet.
2. A public-facing web entry point.
3. Traffic must be inspected for SQL Injection.
4. The database (Azure SQL) must not be accessible over the public internet.

**Recommended Solution:**
1. **Network**: VNet with 2 subnets (`Frontend-Subnet`, `Backend-Subnet`).
2. **Security**: Application Gateway with **WAF SKU** in the `Frontend-Subnet`.
3. **Backend**: Two VMs in the `Backend-Subnet` (no Public IPs).
4. **Database Security**: Use **Azure Private Link** for Azure SQL.
5. **Flow**: Client -> App Gateway (WAF) -> Backend VMs -> Private Link -> Azure SQL.
