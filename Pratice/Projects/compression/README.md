# Linux Disk Compression and Remediation

## 1. Overview

This Ansible use case monitors disk utilization on a target Linux server and performs automated remediation when the configured disk usage threshold is reached.

The workflow follows a threshold-based approach:

- Validate the target IP address, directory path, and disk usage threshold.
- Dynamically add the target Linux server to the Ansible inventory.
- Check the current disk utilization of the specified directory.
- If utilization is below the threshold, report that the system is healthy.
- If utilization reaches or exceeds the threshold, identify files older than 30 days and compress them into an archive.
- Recheck disk utilization after remediation.
- Report whether remediation was successful or escalation is required.

**Important:** The current implementation creates an archive but retains the original files. Therefore, compression does not necessarily reduce the disk usage of the source directory.

## 2. Project Structure

```text
Practice/
└── Projects/
    └── compression/
        ├── calling.yml
        ├── pre_checks.yml
        ├── check_disk_space.yml
        └── remediation.yml
```

| File | Responsibility |
|---|---|
| `calling.yml` | Main orchestration playbook and workflow controller |
| `pre_checks.yml` | Validates mandatory inputs |
| `check_disk_space.yml` | Retrieves current disk utilization |
| `remediation.yml` | Finds old files, creates an archive, and removes old archives |

## 3. Mandatory Inputs

The following variables are expected to be supplied through the Ansible execution environment, such as an AWX survey or extra variables.

| Variable | Description | Example |
|---|---|---|
| `ip_addr` | Target Linux server IPv4 address | `***.***.1.10` |
| `dir_path` | Directory whose filesystem utilization is monitored and whose old files are considered for compression | `/var/log` |
| `threshold` | Disk utilization threshold percentage | `80` |

## 4. Internal Variables

| Variable | Defined in | Description |
|---|---|---|
| `current_usage` | `check_disk_space.yml` | Current disk utilization percentage |
| `disk_result` | `check_disk_space.yml` | Registered output of the disk usage command |
| `old_files_result` | `remediation.yml` | Result of finding files older than 30 days |
| `old_files` | `remediation.yml` | List of files returned by the find operation |
| `list_of_old_files` | `remediation.yml` | Full paths of files older than 30 days |
| `archives_to_delete` | `remediation.yml` | Archive files found in `/tmp` that are older than 60 days |
| `archive_file` | `remediation.yml` | Loop variable representing an archive selected for deletion |

## 5. Execution Flow

### Step 1: Input validation

**File:** `pre_checks.yml`

The main playbook imports the pre-check tasks using `ansible.builtin.import_tasks`.

The following validations are performed:

1. Verify that `ip_addr` is defined.
2. Verify that `ip_addr` is not empty.
3. Validate that `ip_addr` is a valid IPv4 address using `ansible.utils.ipv4`.
4. Verify that `dir_path` is defined and non-empty.
5. Verify that `threshold` is defined and non-empty.

If a pre-check fails, the calling playbook executes its rescue block, displays the failure reason, and ends the play using `meta: end_play`.

### Step 2: Dynamic inventory creation

**File:** `calling.yml`

After successful validation, the target Linux server is dynamically added to the inventory.

- Host name: `ip_addr`
- Inventory group: `Linux`
- Host addition: `ansible.builtin.add_host`
- `no_log: true` is enabled to suppress task output.

The second play targets the dynamically created `Linux` inventory group.

### Step 3: Connection validation

**File:** `calling.yml`

The playbook checks whether the target Linux server is reachable using `ansible.builtin.wait_for_connection`.

Configuration:

| Parameter | Value |
|---|---|
| Delay | 5 seconds |
| Timeout | 30 seconds |

If the connection fails:

- ServiceNow worknotes are updated.
- The target hostname and connection failure reason are included.
- The play fails with a connection failure message.

### Step 4: Initial disk utilization check

**File:** `check_disk_space.yml`

The playbook executes:

```bash
df -h {{ dir_path }} --output=pcent | tail -n 1 | tr -d ' %'
```

The command:

1. Retrieves filesystem utilization for the filesystem containing the specified directory.
2. Displays the percentage-used column.
3. Removes the header using `tail -n 1`.
4. Removes the percentage symbol and whitespace using `tr`.
5. Registers the output in `disk_result`.

The value is then stored in `current_usage`:

```yaml
- name: Set Clean Fact
  ansible.builtin.set_fact:
    current_usage: "{{ disk_result.stdout | trim }}"
```

### Step 5: Threshold evaluation

**File:** `calling.yml`

The current utilization is compared with the configured threshold.

**Scenario A: Disk utilization is below the threshold**

Condition:

```yaml
(current_usage | int) < (threshold | int)
```

Actions:

- Update ServiceNow worknotes with `System Healthy`.
- End the current play using `meta: end_play`.
- Skip the remediation tasks.

**Scenario B: Disk utilization is equal to or above the threshold**

The remediation workflow is executed.

### Step 6: Remediation — Identify old files

**File:** `remediation.yml`

The playbook searches the specified directory for files older than 30 days.

```yaml
ansible.builtin.find:
  paths: "{{ dir_path }}"
  age: 30d
  age_stamp: mtime
```

The search uses modification time (`mtime`) to identify old files.

The returned file information is stored in `old_files_result.files` and then assigned to `old_files`.

A loop extracts the complete file paths into `list_of_old_files`.

### Step 7: Compress the identified files

**File:** `remediation.yml`

The identified files are compressed into a single archive using `community.general.archive`.

Configuration:

| Parameter | Value |
|---|---|
| Source | `list_of_old_files` |
| Destination | `/tmp/logs_backup.tar.gz` |
| Format | `gz` |
| Remove original files | `false` |
| Privilege escalation | Enabled |

The archive task packages the identified files into the configured destination.

**Important:** Since `remove: false` is configured, the original files remain in their source directory after archiving.

### Step 8: Delete old archives

**File:** `remediation.yml`

The playbook searches `/tmp` for `.gz` files older than 60 days.

```yaml
ansible.builtin.find:
  paths: /tmp
  age: 60d
  patterns: "*.gz"
```

The matching archive files are registered in `archives_to_delete`.

A loop then deletes each matching file using:

```yaml
ansible.builtin.file:
  path: "{{ archive_file.path }}"
  state: absent
```

This cleanup is intended to remove old compressed archives and prevent archive accumulation.

### Step 9: Recheck disk utilization

**File:** `calling.yml`

After remediation, `check_disk_space.yml` is executed again.

The updated utilization percentage is stored in `current_usage`.

The playbook evaluates the result and updates ServiceNow.

| Condition | ServiceNow worknotes |
|---|---|
| Current utilization is below threshold | `Remediation Successful` |
| Current utilization is equal to or above threshold | `Escalation Required` |

### Step 10: Failure handling

**File:** `calling.yml`

The main disk monitoring and remediation workflow is enclosed in a block with a rescue section.

If an operation inside this block fails, the rescue section updates ServiceNow with:

`Failed During the process`

The connection failure is handled separately and includes the target hostname and connection error.

## 6. ServiceNow Integration

The workflow directly includes the common ServiceNow task:

```yaml
../../common/snow.yml
```

The included task is delegated to localhost.

ServiceNow worknotes are updated for the following scenarios:

| Scenario | Worknotes |
|---|---|
| Target connection failure | Connection failure and target hostname |
| Disk utilization below threshold | System Healthy |
| Remediation completed and utilization below threshold | Remediation Successful |
| Remediation completed but utilization remains above threshold | Escalation Required |
| Error during the remediation workflow | Failed During the process |

## 7. Technical Components

| Component | Purpose |
|---|---|
| `ansible.builtin.assert` | Validates mandatory input variables |
| `ansible.utils.ipv4` | Validates IPv4 address format |
| `ansible.builtin.import_tasks` | Imports pre-check tasks |
| `ansible.builtin.add_host` | Creates a dynamic inventory host |
| `ansible.builtin.wait_for_connection` | Checks target connectivity |
| `ansible.builtin.shell` | Executes the disk utilization command |
| `ansible.builtin.set_fact` | Stores disk and file information |
| `ansible.builtin.find` | Identifies old files and archives |
| `community.general.archive` | Creates the compressed archive |
| `ansible.builtin.file` | Deletes old archive files |
| `ansible.builtin.include_tasks` | Includes disk checks, remediation, and ServiceNow tasks |
| `block / rescue` | Handles workflow failures |
| `ansible.builtin.meta` | Ends the current play |
| `df` | Retrieves filesystem utilization |
| `ServiceNow REST API` | Updates incident worknotes |

## 8. Dependencies and Requirements

The target Linux server should have:

- SSH connectivity available to Ansible.
- Permission to read the specified directory.
- Appropriate privilege escalation permissions for archive creation and archive cleanup.
- The `df` command available.
- The `community.general` Ansible collection installed for the archive module.

The control environment must also have the `ansible.utils` collection available for IPv4 validation.

## 9. Important Implementation Observations

The following points should be reviewed before treating this workflow as production-ready.

### 9.1 Original files are not removed after compression

Current configuration:

```yaml
remove: false
```

This retains the source files. Consequently, the archive is created, but the source directory's disk utilization may remain unchanged.

If the objective is to reclaim disk space, a carefully controlled deletion or archival strategy is required after verifying the archive.

### 9.2 Empty old-file list is not handled

If no files older than 30 days are found, `list_of_old_files` will not be created because its loop has no items.

The subsequent archive task references that variable.

Initialize the variable before the loop and conditionally execute the archive task when the list is non-empty.

### 9.3 Archive cleanup has a broad search scope

The cleanup searches all `.gz` files under `/tmp` that are older than 60 days.

It is not restricted to archives created by this use case. Therefore, unrelated compressed files may also be deleted.

A safer implementation should use a dedicated archive directory and a specific filename pattern.

### 9.4 Threshold validation should be stronger

The current pre-check verifies only that `threshold` is defined and non-empty.

It should also validate that the threshold is numeric and falls within the permitted percentage range of 0–100.

### 9.5 Final threshold comparison should use numeric conversion

The initial comparison converts both variables to integers:

```yaml
(current_usage | int) < (threshold | int)
```

However, the final conditional uses:

```yaml
{% if current_usage < threshold %}
```

Convert both variables to integers there as well to avoid inconsistent comparison behavior.

### 9.6 Disk utilization is measured for the filesystem containing the directory

The `df` command reports utilization of the filesystem associated with `dir_path`. It does not measure the total size of files inside that directory.

### 9.7 Remediation does not guarantee reduced disk utilization

Because the original files are retained, the post-remediation check may still show utilization above the threshold. In that case, the workflow reports `Escalation Required`, which is consistent with the current logic.

## 10. Final Outcome

This use case implements a threshold-driven Linux disk monitoring and remediation workflow.

It combines:

1. Input validation.
2. Dynamic inventory creation.
3. Linux connectivity verification.
4. Disk utilization monitoring.
5. Identification of files older than 30 days.
6. Archive creation.
7. Cleanup of old compressed archives.
8. Post-remediation disk utilization verification.
9. ServiceNow worknotes integration.
10. Failure handling through Ansible blocks and rescue sections.

**Current implementation status:** The monitoring, archive creation, post-remediation verification, and ServiceNow reporting workflow is present. However, original files are retained, and archive cleanup searches all matching `.gz` files in `/tmp`. These behaviors should be reviewed before production deployment.