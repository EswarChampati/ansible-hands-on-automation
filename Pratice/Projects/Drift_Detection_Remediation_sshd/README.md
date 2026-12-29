# Linux SSH Configuration Drift Detection and Remediation

## 1. Overview

This Ansible use case automates the detection and remediation of configuration drift in the SSH server configuration file (`/etc/ssh/sshd_config`).

A golden configuration file is maintained on the Ansible control node. The playbook compares its checksum with the checksum of the SSH configuration file on the target Linux server.

If both files have identical checksums, the configuration is considered compliant, and no remediation is performed.

If the checksums differ, the playbook:

- Takes a backup of the existing SSH configuration.
- Copies the golden configuration from the control node to the target Linux server.
- Restarts the SSH daemon.
- Attempts to restore the backup if the golden configuration copy fails.
- Performs additional cleanup and SSH restart operations through the `always` block.

## 2. Project Structure

```text
Practice/
└── Projects/
    └── Drift_Detection_Remediation_sshd/
        └── site.yml
```

### File Responsibility

| File | Responsibility |
|---|---|
| `site.yml` | Performs input validation, dynamic inventory creation, checksum comparison, configuration backup, remediation, and SSH service management |

### External Dependencies

| File | Purpose |
|---|---|
| `group_vars/all.yml` | Common Ansible and ServiceNow variables |
| `group_vars/vault.yml` | Encrypted credentials and sensitive variables |
| `common/snow.yml` | Common ServiceNow worknotes update task |

## 3. Mandatory Inputs

The following variables are expected to be supplied through the Ansible execution environment, such as AWX surveys or extra variables.

| Variable | Description | Example |
|---|---|---|
| `ip_addr` | IPv4 address of the target Linux server | `***.***.1.10` |
| `file_path` | Absolute path of the golden SSH configuration file on the control node | `/opt/ansible/golden/sshd_config` |

### Configuration Files

| File | Location |
|---|---|
| Golden SSH configuration | Ansible control node |
| Target SSH configuration | `/etc/ssh/sshd_config` |
| Temporary backup | `/tmp/sshd_config` |

## 4. Internal Variables

| Variable | Description |
|---|---|
| `file_status` | Registered output of the control-node file existence check |
| `control_checksum` | Checksum information of the golden configuration file |
| `manage_checksum` | Checksum information of the target server SSH configuration |
| `snow_path` | Path to the common ServiceNow worknotes update task |
| `ip_addr` | Used to dynamically create the target Linux inventory entry |

## 5. Execution Flow

### Step 1: Input validation

**Execution:** First play on localhost.

The playbook validates the following inputs:

1. Checks whether `ip_addr` is defined.
2. Validates the IPv4 address using `ansible.utils.ipv4`.
3. Checks whether `file_path` is defined and non-empty.
4. Uses the `stat` module to verify that the golden configuration file exists on the control node.

If the golden file does not exist, the playbook fails.

If any task inside the pre-check block fails:

- The rescue block captures the error message.
- A debug message displays the failure reason.
- ServiceNow worknotes are updated with the error.

### Step 2: Dynamic inventory creation

**Execution:** First play on localhost.

After successful validation, the target Linux server is added dynamically.

```yaml
ansible.builtin.add_host:
  group: Linux
  name: "{{ ip_addr }}"
```

| Parameter | Value |
|---|---|
| Inventory group | `Linux` |
| Host name | Supplied IP address |
| Target | Linux server |

The second play executes against the dynamically created `Linux` group.

### Step 3: Target connectivity validation

**Execution:** Second play against Linux.

The playbook verifies connectivity using:

```yaml
ansible.builtin.wait_for_connection:
  delay: 3
  timeout: 30
```

If the connection check fails:

- The rescue block displays the connection failure message.
- ServiceNow worknotes are updated with a connection error.

### Step 4: Calculate the golden configuration checksum

**Task:** Find the checksum of the file on the control node.

The playbook uses:

```yaml
ansible.builtin.stat:
  path: "{{ file_path }}"
  get_checksum: yes
  checksum_algorithm: md5
```

The task is delegated to localhost.

The checksum is registered in:

`control_checksum`

This checksum represents the content of the golden SSH configuration file.

### Step 5: Calculate the target configuration checksum

**Task:** Find the checksum of the file on the managed node.

The playbook checks:

```text
/etc/ssh/sshd_config
```

Using the same MD5 checksum algorithm:

```yaml
ansible.builtin.stat:
  path: /etc/ssh/sshd_config
  get_checksum: yes
  checksum_algorithm: md5
```

Privilege escalation is enabled.

The result is registered in:

`manage_checksum`

### Step 6: Detect configuration drift

The playbook compares the two checksums:

```yaml
when: manage_checksum.stat.checksum == control_checksum.stat.checksum
```

Two possible scenarios exist.

**Scenario A: No configuration drift**

If both checksums match:

- The target SSH configuration is identical to the golden configuration.
- ServiceNow worknotes are updated with `Both are same`.
- The play ends using `meta: end_play`.
- Remediation is skipped.

**Scenario B: Configuration drift detected**

If the checksums differ:

- The target configuration does not match the golden configuration.
- The playbook proceeds with the backup and remediation workflow.

### Step 7: Backup the existing SSH configuration

Before modifying the target configuration, the playbook takes a backup.

Source:

```text
/etc/ssh/sshd_config
```

Destination:

```text
/tmp/sshd_config
```

The copy module uses:

```yaml
remote_src: yes
```

This means both source and destination paths refer to the managed Linux server.

The backup provides a recovery copy if the golden configuration deployment fails.

### Step 8: Deploy the golden SSH configuration

The golden configuration is copied from the control node to the target server.

Source:

```yaml
src: "{{ file_path }}"
```

Destination:

```text
/etc/ssh/sshd_config
```

The task runs with privilege escalation.

This replaces the target SSH configuration with the golden configuration maintained on the control node.

### Step 9: Rollback if configuration deployment fails

The golden configuration copy operation is enclosed in a block with a rescue section.

If the copy operation fails:

1. The rescue block captures the failure message.
2. A debug message displays the error.
3. The previous SSH configuration is restored from `/tmp/sshd_config`.

Rollback operation:

```yaml
ansible.builtin.copy:
  dest: /etc/ssh/sshd_config
  src: /tmp/sshd_config
  remote_src: yes
```

This attempts to restore the original configuration from the managed server's backup.

### Step 10: Restart the SSH service

After the configuration copy block, the playbook attempts to restart the SSH service:

```yaml
ansible.builtin.service:
  name: sshd
  state: restarted
```

If the restart fails:

- The rescue block captures the failure.
- A debug message displays the error.

### Step 11: Always block execution

The outer block contains an `always` section.

The tasks in this section execute regardless of whether the preceding block succeeds or fails.

The supplied tasks are:

**First task:**

Copies:

```text
/etc/ssh/ssh_tmp_operation
```

to:

```text
/etc/ssh/sshd_config
```

using `remote_src: yes`.

It also sets:

- Owner: `root`
- Group: `root`

**Second task:**

Restarts the `sshd` service again.

This section is intended to perform final SSH configuration and service operations after the main workflow.

## 6. ServiceNow Integration

The playbook includes the common ServiceNow task:

```text
../../common/snow.yml
```

ServiceNow worknotes are updated for the following scenarios:

| Scenario | Worknotes |
|---|---|
| Pre-check failure | Captured validation or file verification error |
| Connection failure | Error while connection |
| Golden and target configurations match | Both are same |

The supplied implementation does not explicitly send a ServiceNow notification for successful drift remediation or a final SSH restart failure.

## 7. Technical Components

| Component | Purpose |
|---|---|
| `ansible.builtin.assert` | Validates IP address and golden file path |
| `ansible.builtin.stat` | Checks file existence and calculates checksums |
| `ansible.builtin.fail` | Stops execution when the golden file is missing |
| `ansible.builtin.add_host` | Creates dynamic inventory |
| `ansible.builtin.wait_for_connection` | Validates target connectivity |
| `ansible.builtin.copy` | Backs up and deploys SSH configuration |
| `ansible.builtin.service` | Restarts SSH service |
| `ansible.builtin.include_tasks` | Includes common ServiceNow tasks |
| `ansible.builtin.debug` | Displays failure messages |
| `ansible.builtin.meta` | Ends play execution |
| `block / rescue / always` | Implements failure handling, rollback, and final operations |
| `ansible.builtin.stat` checksum | Detects configuration drift |
| MD5 | Checksum algorithm used for content comparison |
| ServiceNow REST API | Updates worknotes |

## 8. Configuration Drift Detection Logic

The central logic of this use case is checksum comparison.

| Golden checksum | Target checksum | Result |
|---|---|---|
| Match | Match | No drift detected |
| Different | Different | Drift detected; remediation proceeds |

The comparison is based on file content rather than modification timestamps.

This allows the playbook to detect configuration changes even when file timestamps are not useful for determining whether the contents have changed.

## 9. Important Implementation Observations

### 9.1 Critical: Always block overwrites the SSH configuration

The following task is particularly important:

```yaml
ansible.builtin.copy:
  src: /etc/ssh/ssh_tmp_operation
  dest: /etc/ssh/sshd_config
  remote_src: yes
```

This task runs unconditionally inside the `always` block.

It does not use the backup file `/tmp/sshd_config` as its source.

Therefore, it attempts to overwrite the SSH configuration with `/etc/ssh/ssh_tmp_operation` after the main workflow, regardless of whether drift was detected or remediation succeeded.

If this source file does not exist, the task will fail. If it exists, it may overwrite the golden configuration or restored backup.

This behavior must be verified and corrected before production execution.

### 9.2 Connection failure rescue does not stop execution

The inner connection rescue reports the error but does not explicitly fail or end the play.

After a rescued failure, execution can continue to the checksum tasks.

Consider explicitly stopping the play after reporting the connection failure.

### 9.3 Validate SSH configuration before restarting

Before restarting SSH, validate the configuration using:

```bash
sshd -t
```

This checks the configuration syntax and helps prevent deployment of an invalid SSH configuration.

Ideally, perform this validation after copying the golden file and before restarting the service.

### 9.4 Backup file handling

The backup is stored at:

```text
/tmp/sshd_config
```

Consider using a timestamped backup filename to preserve multiple versions and avoid overwriting an earlier backup.

### 9.5 MD5 checksum considerations

MD5 is used to compare file contents. For accidental configuration drift detection, it can be useful.

However, SHA-256 is preferable as a stronger checksum algorithm.

### 9.6 SSH restart failure handling

The service restart rescue only displays the error message.

It does not explicitly restore the previous configuration or send a detailed failure notification to ServiceNow.

Consider integrating rollback and notification logic into this section.

### 9.7 ServiceNow remediation reporting

The current workflow reports when both files are identical, but does not explicitly report:

- Drift detected.
- Golden configuration successfully deployed.
- SSH configuration validation successful.
- SSH restart successful.
- Rollback performed.

Adding these notifications would improve operational traceability.

### 9.8 File ownership and permissions

The golden configuration copy task does not explicitly define owner, group, or file permissions.

For SSH configuration, consider explicitly setting:

- Owner: `root`
- Group: `root`
- Mode: `0600`

Verify the required permissions against your operating system's SSH configuration policy.

## 10. Final Outcome

This use case implements an SSH configuration drift detection and remediation workflow.

The automation performs:

1. Input validation.
2. Golden configuration file existence validation.
3. Dynamic inventory creation.
4. Target connectivity verification.
5. Golden configuration checksum calculation.
6. Target configuration checksum calculation.
7. Configuration drift detection.
8. Backup of the existing SSH configuration.
9. Golden configuration deployment.
10. Rollback attempt when deployment fails.
11. SSH service restart.
12. ServiceNow worknotes updates.

**Current implementation status:** The core checksum comparison, backup, configuration deployment, and restart logic are implemented. However, the unconditional `always` block copy operation needs immediate review because it can overwrite the configuration that was just deployed or restored.