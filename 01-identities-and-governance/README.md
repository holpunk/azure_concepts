# Module 01: Identities and Governance

This module covers how to manage identities using Microsoft Entra ID (Azure AD) and implement governance through RBAC, Policies, and Resource Management.

## 1. Microsoft Entra ID (formerly Azure AD)
### Concept
The foundational identity service in Azure. It manages users, groups, and applications.
### Example
Creating a new user via Azure CLI:
```bash
az ad user create --display-name "John Doe" --password "Pa$$w0rd123" --user-principal-name "john.doe@yourdomain.onmicrosoft.com"
```
### Scenarios
- **Scenario**: A company needs to provide single sign-on (SSO) for their staff to access both Azure resources and external SaaS apps like Slack or Salesforce.
- **Why it matters**: Centralized identity management reduces security risks and simplifies onboarding/offboarding.

---

## 2. Azure Role-Based Access Control (RBAC)
### Concept
Assigning specific permissions to users, groups, or service principals at a specific scope (Management Group, Subscription, Resource Group, or Resource).
### Example
Assigning the "Virtual Machine Contributor" role to a user at the Resource Group level:
```bash
az role assignment create --assignee "user@domain.com" --role "Virtual Machine Contributor" --resource-group "Prod-RG"
```
### Scenarios
- **Scenario**: You want your interns to be able to view resources but not delete or modify them.
- **Why it matters**: Implements the **Principle of Least Privilege**.

---

## 3. Azure Policy
### Concept
Enforcing rules and effects over your resources to ensure compliance.
### Example
A policy that denies the creation of any resource unless it has a `Department` tag.
### Scenarios
- **Scenario**: A company wants to prevent developers from spinning up expensive "G-series" VMs to control costs.
- **Why it matters**: Internal governance and cost control.


---

## 4. Resource Groups (RG)
### Concept
A container that holds related resources for an Azure solution. The resource group includes those resources that you want to manage as a group.
### Key Features
- **Lifecycle**: If you delete a Resource Group, all resources inside it are deleted. This is useful for dev/test environments.
- **Resource Movement**: You can move most resources between RGs, but some have limitations or require downtime.
- **Resource Locks**: 
    - `CanNotDelete`: Resources can be read/modified but not deleted.
    - `ReadOnly`: Resources can only be read (cannot update or delete).

### Example: Creating a Lock
```bash
az lock create --name "PreventDeletion" --lock-type "CanNotDelete" --resource-group "Prod-RG"
```

---

## 5. Subscription Types & Licensing
Azure offers various ways to purchase and manage resources. Choosing the right one is critical for budget and support.

### Common Subscription Types
| Subscription | Best For | Highlights |
| :--- | :--- | :--- |
| **Free Account** | Learning/Testing | $200 credit + several free services for 12 months. |
| **Pay-As-You-Go (PAYG)** | Startups/Small Ops | No upfront cost, billed monthly based on usage. |
| **Enterprise Agreement (EA)** | Large Organizations | Committed spend, discounted rates, centralized management. |
| **CSP (Cloud Solution Provider)** | Resellers | Managed by a partner, unified billing. |
| **Student** | Students | $100 credit, no credit card required. |

### Azure Hybrid Benefit (AHB)
> [!IMPORTANT]
> **What is it?** A licensing benefit that lets you bring your on-premises Windows Server and SQL Server licenses (with Software Assurance) to Azure.
> **Impact**: It can reduce the cost of running VMs by up to 40% because you only pay the "base compute rate" and not the license fee.

---

## 🧭 Plan Decisions: SKUs & Tiers

The selection of your SKU/Tier changes available features across Identity and Subscriptions.

### Entra ID (Identity) Tiers
| Feature | Entra ID Free | Entra ID P1 | Entra ID P2 |
| :--- | :--- | :--- | :--- |
| **Conditional Access** | No | Yes | Yes |
| **Identity Protection** | No | No | Yes |
| **PIM** | No | No | Yes (Just-in-Time) |
| **MFA** | Basic | Custom | Full Risk-based |

### Subscription & Support
| Decision | Impact |
| :--- | :--- |
| **Tags** | Used for cost center identification and automation. Policy can enforce them. |
| **Spending Limits** | Only available on **Free** and **Student** subscriptions to prevent overages. |
| **Support Plans** | **Basic** (Free), **Developer**, **Standard**, and **Professional Direct**. |

---

## 🎯 Knowledge Check & Interview Preparation

### 1. Resource Management
- **Q: Can a resource belong to multiple Resource Groups?**
  - **A**: No. A resource can only belong to one RG at a time.
- **Q: Does a resource have to be in the same region as its Resource Group?**
  - **A**: No. An RG stores metadata about the resources, but the resources themselves can be in any region.

### 2. Governance & Compliance
- **Q: Which takes precedence: an RBAC "Owner" role or a "ReadOnly" Resource Lock?**
  - **A**: The **Resource Lock** takes precedence. Even an Owner cannot delete a resource if a `CanNotDelete` lock is in place (they must remove the lock first).
- **Q: What happens if you apply a Policy at the Management Group level?**
  - **A**: It is inherited by all Subscriptions and Resource Groups inside that Management Group.

### 3. Licensing & Costs
- **Q: Can you apply Azure Hybrid Benefit to a SQL Database?**
  - **A**: Yes, it applies to both Virtual Machines and Azure SQL services.
- **Q: How can you prevent an accidental deletion of a production database?**
  - **A**: Apply a `CanNotDelete` Resource Lock at the resource or resource group level.
- **Q: Does a Resource Lock on an RG apply to new resources added later?**
  - **A**: Yes. Locks are inherited. Any new resource created in or moved into a locked RG will automatically inherit that lock.
- **Q: What is the main requirement to use Azure Hybrid Benefit?**
  - **A**: You must have an active **Software Assurance (SA)** or a qualifying subscription for your on-premises licenses.
- **Q: Can you move a resource between two subscriptions in different tenants?**
  - **A**: No. Resource movement is generally limited to subscriptions within the same Microsoft Entra tenant.

---

## 🚀 Practical Challenge: Multi-Tenant Governance
**Scenario**: You are managing a large enterprise. You need to:
1. Ensure every resource has a `CreatedBy` tag.
2. Prevent anyone from deleting the "Core-Networking-RG".
3. Minimize costs for Windows VMs using existing on-prem licenses.

**Recommended Solution:**
1. **Compliance**: Use **Azure Policy** to enforce the `CreatedBy` tag.
2. **Safety**: Apply a `CanNotDelete` lock to the `Core-Networking-RG`.
3. **Savings**: Enable **Azure Hybrid Benefit** on all Windows Server VMs.
