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

## 🧭 Plan Decisions: How Pricing Affects Your Choices

The SKU/Tier you choose for your subscription or Entra ID tenant changes available features:

| Feature | Entra ID Free | Entra ID P1 | Entra ID P2 |
| :--- | :--- | :--- | :--- |
| **Conditional Access** | No | Yes | Yes |
| **Identity Protection** | No | No | Yes (Risk-based policies) |
| **PIM (Privileged Identity Management)** | No | No | Yes |
| **MFA** | Basic (Security Defaults) | Rich user-based MFA | Full Identity Protection |

**Impact on Decision:**
- If you need **Just-In-Time (JIT)** access for administrators, you *must* select **Entra ID P2**.
- If you only need basic SSO, the **Free** tier might suffice, but you lose advanced security controls.
