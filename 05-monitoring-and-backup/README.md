# Module 05: Monitor and Maintain Azure Resources

Maintaining your environment involves tracking performance and ensuring data can be recovered in case of failure.

## 1. Azure Monitor
### Concept
A comprehensive solution for collecting, analyzing, and acting on telemetry from your cloud and on-premises environments.
### Components
- **Metrics**: Numerical values that describe some aspect of a system at a particular time.
- **Logs**: Different types of data organized into records with different sets of properties. Use **Kusto Query Language (KQL)** to query.

### Example KQL Query
Finding VMs with high CPU:
```kusto
InsightsMetrics
| where Origin == "vm.azm.ms"
| where Name == "UtilizationPercentage"
| summarize AggregatedValue = avg(Val) by Computer
| where AggregatedValue > 80
```

---

## 2. Azure Backup
### Concept
Protects your data from deletion or corruption. Uses **Recovery Services Vaults**.
### Scenarios
- **Scenario**: A user accidentally deletes a critical file on a VM.
- **Why it matters**: Allows "Point-in-Time" restoration of files, disks, or whole VMs.

---

## 🧭 Plan Decisions: Monitoring & Backup Costs

Costs in Monitoring and Backup are driven by data volume and retention.

| Service Feature | Basic / Default | Premium / Advanced |
| :--- | :--- | :--- |
| **Log Analytics Retention** | First 31 days free | Paid retention up to 2 years (or 7+ years in Archive) |
| **Backup Storage** | LRS (Cheaper) | GRS (Safest - protects vs Region failure) |
| **Alerts** | Standard Email/SMS | Action Groups with Logic Apps/Webhooks (Automation) |

**Impact on Decision:**
- **Replication**: If you need to recover from a regional catastrophe, your Recovery Services Vault *must* be set to **GRS (Geo-Redundant)** before you start backing up items. You cannot change this easily once data is present.
- **Log Data Ingestion**: Advanced monitoring (Insights) can generate massive amounts of log data. Be careful with "All logs" collection on high-traffic systems, as **Log Analytics ingestion costs** can surprise you.
