# Automated Linux Infrastructure Audit and ServiceNow Worknotes Update

## 1. Overview

This Ansible use case automates the infrastructure audit of multiple Linux servers by collecting system-level information and performance statistics.

The automation validates the incoming server IP addresses, checks SSH connectivity, performs multiple Linux infrastructure audits, consolidates the results into a single report, and updates the corresponding ServiceNow incident/task directly through the ServiceNow REST API.

**Integration:** Direct Ansible-to-ServiceNow REST API integration. No iAutomate dependency.

## 2. Use Case Flow

1. **Input Collection**
   - Receives a JSON-formatted list of Linux server IP addresses.
   - Receives ServiceNow authentication credentials and API URL.
   - Identifies the target ServiceNow incident/task using its sys_id.

2. **IP Address Validation**
   - Converts the incoming CMDB IP list from JSON format.
   - Separates IPv4 and non-IPv4 addresses using regex.
   - Excludes non-IPv4 addresses from the audit.
   - Dynamically adds valid IPv4 addresses to the `audited_servers` inventory group.

3. **Initialize Audit Report**
   - Creates a consolidated audit report on the Ansible controller.
   - Records the report generation timestamp in IST.
   - Adds an incompatibility notice for skipped addresses.

4. **Linux Server Connectivity Check**
   - Connects to each Linux server sequentially using SSH.
   - Validates connectivity using `wait_for_connection`.
   - Gathers operating system and system-level facts.
   - Records hostname, operating system and connectivity status.
   - If a server is unreachable, records the failure and skips its remaining audit tasks.

5. **Linux Infrastructure Audit**

   The following audits are performed on each reachable Linux server:

   | Audit | Description |
   |---|---|
   | Local Users Audit | Retrieves local user accounts and categorizes normal and system users based on UID. |
   | Storage Audit | Executes the storage audit task file to collect storage-related information. |
   | Volume Group Audit | Collects LVM volume group details, free space and free-space percentage. |
   | Reboot Audit | Retrieves the last system boot time and system timezone. |
   | Services Audit | Identifies running services and calculates their total count. |
   | Performance Utilization Audit | Collects CPU load average and calculates memory utilization percentage. |

6. **Report Consolidation**
   - Appends individual server audit results into a single report.
   - Maintains separate sections for each audited server.
   - Records successful and failed connectivity details.
   - Stores the consolidated report on the Ansible controller.

7. **ServiceNow Worknotes Update**
   - Reads the finalized audit report.
   - Decodes the report content from Base64.
   - Connects directly to the ServiceNow REST API.
   - Updates the specified ServiceNow incident/task worknotes with the complete audit report.
   - Retries the API request up to three times with a five-second delay.

## 3. Input Parameters

### Mandatory Inputs

| Variable | Description | Example |
|---|---|---|
| `cmdb_ips` | JSON-formatted list of target server IP addresses | `["***.***.1.10","***.***.1.20"]` |
| `Username_SNOW` | ServiceNow authentication username | Provided through secrets |
| `Password_SNOW` | ServiceNow authentication password | Provided through secrets |
| `url` | ServiceNow REST API base URL | ServiceNow instance API endpoint |
| `ctask_sysid` | Target ServiceNow task/incident sys_id | Configured sys_id |
| SSH connection variables | Credentials and connection details for Linux servers | `ansible_user`, SSH authentication |

### Internal Variables

| Variable | Description |
|---|---|
| `report_path` | Location of the consolidated audit report |
| `ipv4_regex` | Regex pattern used to validate IPv4 addresses |
| `ipv4_list` | List of valid IPv4 addresses |
| `ipv6_list` | List of addresses that do not match the IPv4 regex |
| `audited_servers` | Dynamic inventory group containing valid IPv4 hosts |

## 4. Audit Details

### 4.1 Local Users Audit
- Fetches local user account information using the `getent` module.
- Identifies normal users based on UID greater than or equal to 1000.
- Calculates:
  - Total local accounts.
  - Normal user count.
  - System user count.

### 4.2 Storage Audit
- Executes the dedicated `storage_audit.yml` task file.
- Collects storage-related audit information.

### 4.3 Volume Group Audit
- Retrieves LVM volume group information from Ansible system facts.
- Reports:
  - Volume group names.
  - Total volume group size.
  - Available free space.
  - Free-space percentage.

### 4.4 Reboot Audit
- Retrieves the last system boot time using `uptime -s`.
- Identifies the system timezone.

### 4.5 Services Audit
- Collects service information using `service_facts`.
- Filters services in the running state.
- Reports the total number and names of running services.

### 4.6 Performance Utilization Audit
- Retrieves the one-minute CPU load average.
- Calculates memory utilization percentage.
- Reports the total number of available CPU cores for load comparison.

## 5. Output and Deliverables

The automation generates a consolidated report containing:

- Server hostname and operating system details.
- Server connectivity status.
- Local user account statistics.
- Storage audit information.
- LVM volume group information.
- Last reboot time.
- Running services.
- CPU load average.
- Memory utilization.
- Skipped non-IPv4 addresses.
- Connectivity failure information.

**Report Location:**

`/tmp/assessment3_rollno_ChampatiEswar_report.txt`

## 6. ServiceNow Integration

The automation directly integrates with ServiceNow using the Ansible `uri` module.

**Integration workflow:**

1. Reads the completed audit report using the `slurp` module.
2. Decodes the report content using Base64 decoding.
3. Sends an HTTP PUT request to the ServiceNow REST API.
4. Updates the `work_notes` field of the specified task/incident.
5. Retries the request if the update is unsuccessful.

**Result:** The complete Linux infrastructure audit report is available directly in the corresponding ServiceNow worknotes.

## 7. Technical Stack

| Component | Technology |
|---|---|
| Automation | Ansible |
| Target Operating System | Linux |
| Connectivity | SSH |
| Dynamic Inventory | Ansible `add_host` |
| System Information | Ansible Facts |
| User Information | `getent` |
| Service Information | `service_facts` |
| API Integration | Ansible `uri` module |
| ITSM Platform | ServiceNow |
| Result Delivery | ServiceNow Worknotes |
| Report Format | Text file |

## 8. Execution Sequence

```text
calling.yml
    |
    v
Validate Incoming IP Addresses
    |
    v
Separate IPv4 and Non-IPv4 Addresses
    |
    v
Create Dynamic Inventory Group
    |
    v
Initialize Consolidated Audit Report
    |
    v
Linux Server Audit (Serial Execution)
    |
    +----> SSH Connectivity Check
    |
    +----> Gather System Facts
    |
    +----> Local Users Audit
    |
    +----> Storage Audit
    |
    +----> Volume Group Audit
    |
    +----> Reboot Audit
    |
    +----> Services Audit
    |
    +----> Performance Utilization Audit
    |
    v
Consolidate Audit Report
    |
    v
Read Finalized Report
    |
    v
Update ServiceNow Worknotes Directly
    |
    v
Audit Completed
```

## 9. Important Notes

- IPv4 addresses are selected for auditing; non-IPv4 addresses are skipped.
- Linux servers are audited sequentially using `serial: 1`.
- Unreachable servers are recorded as failed without stopping the complete audit workflow.
- Audit results are consolidated into a single report.
- ServiceNow worknotes are updated directly through the REST API.
- No iAutomate integration or dependency is involved.
- ServiceNow credentials should be securely maintained and not hardcoded in the playbook.
