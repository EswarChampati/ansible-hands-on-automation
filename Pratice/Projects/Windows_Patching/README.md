# Windows Patching with Reboot Management

## 1. Overview

This Ansible use case automates Windows operating system patching with controlled reboot management and post-patching service validation.

The workflow performs the following operations:

- Validates the target Windows server IP address.
- Dynamically adds the Windows server to the Ansible inventory.
- Establishes connectivity using WinRM.
- Searches for available Critical and Security updates.
- Identifies whether updates are available.
- Extracts the update size information.
- Installs the identified updates without automatically rebooting.
- Initiates a controlled reboot.
- Verifies that the Windows Print Spooler service is running after reboot.
- Updates ServiceNow with the patching execution status.

The objective is to automate Windows security and critical update installation while maintaining control over the reboot process.

## 2. Project Structure

```text
Practice/
└── Projects/
    └── Windows_Patching/
        └── calling.yml
```

### File Responsibility

| File | Responsibility |
|---|---|
| `calling.yml` | Controls IP validation, dynamic inventory, WinRM connectivity, update discovery, installation, reboot, service verification, and ServiceNow reporting |

### External Dependencies

| File | Purpose |
|---|---|
| `group_vars/vault.yml` | Stores sensitive Windows administrator credentials |
| `group_vars/all.yml` | Stores common Ansible and ServiceNow variables |
| `common/snow.yml` | Common ServiceNow worknotes update task |

## 3. Mandatory Inputs and Credentials

### Mandatory input

| Variable | Description | Example |
|---|---|---|
| `ip_addr` | IPv4 address of the target Windows server | `***.***.1.20` |

### Credentials

| Variable | Description |
|---|---|
| `windows_admin_pass` | Windows Administrator account password, loaded from the encrypted vault |

### Windows Connection Configuration

| Parameter | Value |
|---|---|
| Connection | WinRM |
| Transport | NTLM |
| Username | Administrator |
| Port | 5985 |
| Certificate validation | Ignore |
| Inventory group | windows |

## 4. Internal Variables

| Variable | Description |
|---|---|
| `updates_checks` | Registered output of the Windows update search |
| `updates_list` | Converts the filtered update dictionary into a list of key-value dictionaries |
| `kb_aggregate_string` | Stores the KB size values collected from the discovered updates |
| `service_status` | Registered output of the post-reboot Windows service status check |
| `snow_notes` | Worknotes content sent to ServiceNow |

## 5. Execution Flow

### Step 1: IP address validation

**File:** `calling.yml`

The first play executes on localhost.

The playbook validates the target Windows server IP address using `ansible.builtin.assert`.

Validation conditions:

1. `ip_addr` must be defined.
2. `ip_addr` must not be empty.
3. `ip_addr` must satisfy the IPv4 validation filter `ansible.utils.ipv4`.

If validation fails:

- The rescue block displays a message asking for the correct environment variables.
- The play is terminated using `meta: end_play`.

### Step 2: Dynamic Windows inventory creation

After successful validation, the Windows host is dynamically added to the inventory.

```yaml
ansible.builtin.add_host:
  name: "{{ ip_addr }}"
  ansible_connection: winrm
  ansible_winrm_transport: ntlm
  ansible_winrm_server_certs_validation: ignore
  ansible_user: Administrator
  ansible_password: "{{ windows_admin_pass }}"
  ansible_port: 5985
  group: windows
```

The dynamic inventory contains:

| Parameter | Configuration |
|---|---|
| Host | Supplied Windows IP |
| Group | windows |
| Connection | WinRM |
| Authentication | NTLM |
| User | Administrator |
| Port | 5985 |

`no_log: true` is enabled to prevent sensitive connection information from being displayed in task output.

### Step 3: Windows connectivity validation

**Execution:** Second play against the `windows` group.

The playbook checks connectivity using:

```yaml
ansible.builtin.wait_for_connection:
  delay: 5
  timeout: 60
```

If the connection fails:

1. The rescue block captures the failure reason.
2. ServiceNow worknotes are updated with the target hostname and error.
3. The play is terminated using `meta: end_play`.

### Step 4: Search for available Windows updates

The playbook searches for updates using:

```yaml
ansible.windows.win_updates:
  category_names:
    - CriticalUpdates
    - SecurityUpdates
  state: searched
```

This searches for updates belonging to:

- Critical Updates
- Security Updates

The result is registered in:

`updates_checks`

The task does not install updates at this stage. It only searches for applicable updates.

### Step 5: Extract the available update information

The playbook converts the filtered update dictionary into a list:

```yaml
updates_list: "{{ updates_checks.filtered_updates | dict2items }}"
```

This allows the playbook to process the update information as a list of key-value dictionaries.

The extracted list is displayed using a debug task.

### Step 6: Check whether updates are available

The playbook evaluates:

```yaml
when: (updates_list | length) == 0
```

**Scenario A: No updates available**

If the list is empty:

- ServiceNow is updated with an up-to-date message.
- The play ends using `meta: end_play`.
- Installation and reboot operations are skipped.

**Scenario B: Updates are available**

If the list contains one or more entries, the workflow proceeds to update size collection and installation.

### Step 7: Calculate update size information

The playbook extracts the KB values from the update information:

```yaml
kb_aggregate_string: "{{ updates_list | map(attribute='value.kb') | flatten | join(', ') }}"
```

The resulting value is stored in `kb_aggregate_string`.

This variable is subsequently included in the ServiceNow installation notification.

**Note:** The variable contains a comma-separated collection of KB values. It is not an aggregate numerical total of all update sizes.

### Step 8: Install Windows updates without automatic reboot

The playbook installs the available Critical and Security updates:

```yaml
ansible.windows.win_updates:
  category_names:
    - SecurityUpdates
    - CriticalUpdates
  state: installed
  reboot: false
```

The important configuration is:

`reboot: false`

This prevents the update installation task from automatically rebooting the server.

The playbook retains control of the reboot process and performs it in the subsequent block.

After successful installation, ServiceNow worknotes are updated with:

- The collected KB information.
- Confirmation that installation is complete.
- Information that the reboot is being initiated.

### Step 9: Installation failure handling

The update installation and success notification are enclosed in a block with a rescue section.

If installation or its success notification fails:

1. The rescue block captures the failure reason.
2. ServiceNow worknotes are updated with the installation error.
3. The play is terminated using `meta: end_play`.

### Step 10: Controlled Windows reboot

After successful installation, the playbook executes the reboot operation using:

```yaml
ansible.windows.win_updates:
  msg: "Reboot initiated by Ansible"
  pre_reboot_delay: 15
  post_reboot_delay: 15
  reboot_timeout: 1200
```

Configuration:

| Parameter | Value |
|---|---|
| Reboot message | Reboot initiated by Ansible |
| Pre-reboot delay | 15 seconds |
| Post-reboot delay | 15 seconds |
| Reboot timeout | 1200 seconds |

This operation manages the reboot after patch installation.

### Step 11: Post-reboot critical service verification

After the reboot task completes, the playbook verifies that the Windows Print Spooler service is running.

```yaml
ansible.windows.win_service:
  name: Spooler
```

The task result is registered in:

`service_status`

The following condition is evaluated:

```yaml
failed_when: service_status.state != 'running'
```

If the service is not running, the task is considered failed.

This provides a basic post-reboot service health check.

### Step 12: Final ServiceNow success notification

If the reboot and service verification succeed, ServiceNow is updated with:

`SUCCESS: Server rebooted successfully. Critical services are running. Patching cycle complete.`

This represents the successful completion of the patching workflow.

### Step 13: Post-installation failure handling

The reboot and service verification tasks are enclosed in another block with a rescue section.

If any operation in this block fails:

- The rescue block captures the error.
- ServiceNow worknotes are updated with the post-installation failure reason.
- The play is terminated using `meta: end_play`.

## 6. ServiceNow Integration

The playbook directly includes:

```text
../../common/snow.yml
```

ServiceNow tasks are configured to execute using the local connection.

### Notification scenarios

| Scenario | ServiceNow worknotes |
|---|---|
| Update search finds no updates | Server is up to date |
| Initial WinRM connection failure | Target hostname and connection failure |
| Update installation succeeds | KB information and reboot initiation message |
| Update installation fails | Installation failure reason |
| Reboot and service verification succeed | Patching cycle complete |
| Reboot or service verification fails | Post-installation failure reason |

## 7. Technical Components

| Component | Purpose |
|---|---|
| `ansible.builtin.assert` | Validates target IP address |
| `ansible.builtin.add_host` | Creates dynamic Windows inventory |
| `ansible.builtin.wait_for_connection` | Validates WinRM connectivity |
| `ansible.windows.win_updates` | Searches and installs Windows updates |
| `ansible.builtin.set_fact` | Stores update information |
| `ansible.builtin.debug` | Displays update information |
| `ansible.windows.win_service` | Checks Windows service state |
| `ansible.builtin.include_tasks` | Includes common ServiceNow tasks |
| `ansible.builtin.meta` | Ends play execution |
| `block / rescue` | Implements failure handling |
| `dict2items` | Converts update dictionaries into a list |
| `map` | Extracts KB values |
| `flatten` | Flattens nested lists |
| `join` | Combines KB values into a string |
| WinRM | Remote Windows management |
| NTLM | Windows authentication |
| ServiceNow REST API | Updates incident worknotes |

## 8. Windows Patching Workflow

The complete workflow can be represented as follows:

```text
Start
  |
  v
Validate IP Address
  |
  v
Create Dynamic Windows Inventory
  |
  v
Check WinRM Connectivity
  |
  +---- Connection Failed
  |          |
  |          v
  |     Update ServiceNow
  |          |
  |          v
  |       End Play
  |
  v
Search Critical and Security Updates
  |
  v
Are Updates Available?
  |
  +---- No
  |      |
  |      v
  |  Update ServiceNow: Up to Date
  |      |
  |      v
  |    End Play
  |
  v
Collect KB Information
  |
  v
Install Updates Without Reboot
  |
  +---- Installation Failed
  |          |
  |          v
  |     Update ServiceNow
  |          |
  |          v
  |       End Play
  |
  v
Initiate Controlled Reboot
  |
  v
Verify Spooler Service
  |
  +---- Verification Failed
  |          |
  |          v
  |     Update ServiceNow
  |
  v
Update ServiceNow: Patching Complete
  |
  v
End
```

## 9. Dependencies and Requirements

### Ansible collection

The following collection is required:

- `ansible.windows`
- `ansible.utils`

### Target Windows server requirements

- Windows operating system.
- WinRM enabled and reachable.
- NTLM authentication configured.
- Administrator account credentials.
- Network access to the configured Windows Update source.
- Permission to install Windows updates and reboot.
- Access to the Print Spooler service for post-reboot verification.

### Control environment requirements

- Ansible installed.
- Required Ansible collections installed.
- Access to the encrypted vault file.
- Access to the common ServiceNow task.
- ServiceNow credentials configured securely.

## 10. Important Implementation Observations

### 10.1 Update size calculation is not an actual total

The current expression:

```yaml
kb_aggregate_string: "{{ updates_list | map(attribute='value.kb') | flatten | join(', ') }}"
```

collects KB information into a comma-separated string.

It does not add the values together or calculate a total size.

If the intention is to calculate the total download size, the update metadata needs to be inspected and a numeric aggregation implemented.

### 10.2 Verify the update metadata structure

The expression assumes that every update entry contains:

```yaml
value.kb
```

Verify the actual `filtered_updates` structure returned by your installed Ansible Windows collection before relying on this expression.

### 10.3 Reboot operation should be reviewed

The reboot task uses `ansible.windows.win_updates` again, but does not specify `state: installed` or `state: searched`.

For a dedicated reboot operation, `ansible.windows.win_reboot` is generally the clearer module.

It provides explicit reboot handling and waits for the machine to return.

### 10.4 Service verification is limited to Spooler

The playbook checks only the Windows Print Spooler service.

This does not establish that every critical application or infrastructure service is healthy.

If the target server has additional business-critical services, include them in the validation workflow.

### 10.5 Service installation and reboot reporting

The installation success message says that updates are installed and reboot is initiated.

However, the reboot happens in a separate block. Consider reporting installation completion and reboot completion as separate statuses for clearer operational tracking.

### 10.6 Connection validation error handling

The first connection rescue correctly reports the connection error and ends the play.

The installation and reboot blocks also contain rescue handling, which provides a clear separation between installation failures and post-installation failures.

### 10.7 Update search scope

Only the following categories are searched and installed:

- CriticalUpdates
- SecurityUpdates

Other Windows Update categories, such as Definition Updates or Update Rollups, are not explicitly included.

### 10.8 Windows credential security

The Windows administrator password is loaded from the encrypted vault and the dynamic inventory task uses `no_log: true`.

Continue keeping the password out of debug messages and ServiceNow worknotes.

### 10.9 WinRM certificate validation

The current configuration disables certificate validation:

```yaml
ansible_winrm_server_certs_validation: ignore
```

This is common in some lab environments using HTTP or self-signed certificates. For production environments, use an appropriately secured WinRM HTTPS configuration and certificate validation.

## 11. Final Outcome

This use case implements an automated Windows patching workflow with controlled reboot and post-reboot validation.

The automation performs:

1. Target IP validation.
2. Dynamic Windows inventory creation.
3. WinRM connectivity verification.
4. Critical and Security update discovery.
5. Update availability evaluation.
6. KB information extraction.
7. Windows update installation without automatic reboot.
8. Controlled reboot management.
9. Post-reboot Print Spooler service verification.
10. ServiceNow success and failure reporting.

**Current implementation status:** The update discovery, installation, reboot management, and service validation workflow is implemented. The update-size aggregation and dedicated reboot operation should be reviewed, and the post-reboot health check can be expanded to include additional business-critical services.