# Module 02: Implement and Manage Storage

Managing data in Azure requires understanding different storage types, redundancy options, and access security.

## 1. Storage Account Blobs
### Concept
Object storage for unstructured data. Divided into containers.
### Access Tiers
- **Hot**: Optimized for frequent access.
- **Cool**: Lower storage cost, higher access cost ($).
- **Archive**: Lowest storage cost, but data must be "rehydrated" before use.
### Example
Uploading a file to a blob container via CLI:
```bash
az storage blob upload --account-name "mystorage" --container-name "images" --name "logo.png" --file "./logo.png"
```
### Scenarios
- **Scenario**: Storing logs that are rarely accessed but must be kept for 7 years for compliance. Use **Archive** tier.
- **Why it matters**: Significant cost savings for long-term data retention.

---

## 2. Azure Files
### Concept
Managed file shares accessible via SMB or NFS.
### Example
Creating a file share:
```bash
az storage share create --account-name "mystorage" --name "shared-docs"
```
### Scenarios
- **Scenario**: Migrating a legacy application from on-premises that expects a mapped drive (Z: drive).
- **Why it matters**: Zero-code change migration for file-dependent apps.

---

## 3. Redundancy Options
### Concept
- **LRS**: Locally Redundant (3 copies in 1 DC).
- **ZRS**: Zone Redundant (3 copies in 3 DCs in 1 region).
- **GRS**: Geo-redundant (Replicated to a secondary region).

---

## 🧭 Plan Decisions: How Pricing & SKUs Affect Your Choices

Selecting the right Storage Tier and Replication strategy is a balance of Cost vs. Durability.

| Plan/Tier | Use Case | Cost Factor | Recovery Point Objective (RPO) |
| :--- | :--- | :--- | :--- |
| **Standard LRS** | Development / Non-critical data | Lowest | High (if DC fails, data is lost) |
| **Standard GRS** | Production / Disaster Recovery | Medium-High | Low (Data exists in another region) |
| **Premium (SSD)** | High IOPS / Low Latency | Highest | Very low latency |

**Impact on Decision:**
- If you are building a **High-Performance Database** on a VM, you must choose **Premium SSD v2** or **Ultra Disk**.
- If you are storing **Backups**, **Standard GRS** is often the minimum requirement for enterprise compliance.
- Choosing **ZRS** over **LRS** protects you from an entire data center outage without the latency of Geo-replication.
