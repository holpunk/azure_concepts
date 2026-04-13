# Module 03: Deploy and Manage Azure Compute Resources

Azure Compute provides various ways to run your applications, from full control (VMs) to managed platforms (App Services).

## 1. Virtual Machines (VMs)
### Concept
Infrastructure-as-a-Service (IaaS). You manage the OS and everything above it.
### Availability Strategies
- **Availability Sets**: Protects against hardware failures within a Data Center (Fault Domains) and updates (Update Domains). 99.95% SLA.
- **Availability Zones**: Protects against entire Data Center failures by placing VMs in different physical buildings. 99.99% SLA.

### Example
Creating a VM with an Availability Set:
```bash
az vm create --resource-group "Compute-RG" --name "WebVM" --image "Ubuntu2204" --availability-set "Web-AS"
```

---

## 2. Virtual Machine Scale Sets (VMSS)
### Concept
Automatically creates and manages a group of identical, load-balanced VMs.
### Scenarios
- **Scenario**: An e-commerce site expects a spike in traffic during Black Friday.
- **Why it matters**: Automates scaling up/down to handle load and save costs during idle times.

---

## 3. Azure App Service
### Concept
Platform-as-a-Service (PaaS). You only manage the code; Azure manages the infrastructure and OS.
### Scenarios
- **Scenario**: You have a Python or .NET web app and don't want to worry about patching the server.
- **Why it matters**: Faster deployment and lower operational overhead.

---

## 🧭 Plan Decisions: How Service Plans Affect Your Choices

In Compute, the **App Service Plan** or **VM Size** directly dictates the features available.

| Feature | App Service: Free/Shared | App Service: Basic/Standard | App Service: Premium/Isolated |
| :--- | :--- | :--- | :--- |
| **Custom Domains** | No (Free) / Shared (Shared) | Yes | Yes |
| **Auto-scaling** | No | Yes | Yes (more instances) |
| **VNet Integration** | No | Yes | Yes |
| **SLAs** | None | 99.95% | 99.95% - 99.99% |

**Impact on Decision:**
- **VNet Integration**: If your app needs to talk to a SQL Database inside a private Virtual Network, you *cannot* use the **Free/Shared** tier. You must move to at least **Basic/Standard**.
- **Performance**: VM sizing (e.g., D-series vs B-series). **B-series** are burstable and cheaper but will throttle performance if the credits run out. Not suitable for constant high-load databases.
