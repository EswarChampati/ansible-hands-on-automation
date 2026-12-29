# Ansible Hands on and Infrastructure Automation

## 1. Project Overview

This repository contains Linux and Windows automation use cases developed with Ansible. It includes individual operational playbooks, reusable roles, shared configuration, ServiceNow integration, and larger infrastructure practice projects.

The repository is organized into two main areas:

1. **Core automation** — standalone Linux and Windows playbooks supported by reusable roles.
2. **Practice projects** — end-to-end automation projects covering compression and disk remediation, Docker and PostgreSQL, SSH drift remediation, logical-volume expansion, Windows patching, and server hardening.

The use cases demonstrate system administration, configuration management, package and service operations, storage management, security hardening, patching, infrastructure remediation, and ITSM integration.

> This documentation reflects the repository layout shown in the latest project structure and the playbooks and role files shared during review. The implementation notes also identify areas that should be corrected or validated before production use.

---

## 2. Repository Structure

```text
ansible-training/
├── common/
│   └── snow.yml
│
├── group_vars/
│   ├── all.yml
│   └── vault.yml / secrets.yml
│
├── Linux_Server_prechecks/
│
├── playbooks/
│   ├── Linux/
│   │   ├── backup_file.yml
│   │   ├── copy_files.yml
│   │   ├── delete_files_older.yml
│   │   ├── directory_creation.yml
│   │   ├── disk_usage.yml
│   │   ├── list_all_older_files_linux.yml
│   │   ├── restart_service.yml
│   │   ├── RPM_Extract.yml
│   │   ├── show_existing_users.yml
│   │   ├── size_of_volume_group.yml
│   │   ├── update_linux_password.yml
│   │   ├── user_creation_linux.yml
│   │   └── user_existence_check.yml
│   │
│   └── Windows/
│       ├── check_size_of_c_drive.yml
│       ├── directory_creation.yml
│       ├── group_creation.yml
│       ├── list_all_installed_packages.yml
│       ├── list_all_running_process.yml
│       ├── spooler_restart.yml
│       ├── user_creation.yml
│       └── winzip_install.yml
│
├── Practice/
│   └── Projects/
│       ├── compression/
│       ├── DockerSetup/
│       ├── Drift_Detection_Remediation_sshd/
│       ├── logical_volume/
│       ├── Server_Hardening/
│       └── Windows_Patching/
│
├── roles/
│   ├── Linux/
│   │   ├── delete_older_files_tmp/
│   │   ├── linux_user_creation/
│   │   ├── RPM_extract/
│   │   └── update_linux_password/
│   │
│   └── Windows/
│       ├── install_winzip/
│       ├── list_all_running_processes/
│       └── user_creation/
│
└── inventory.yml
```

*The tree above represents the latest screenshot. Role task paths and capitalization should be checked against the actual filesystem before running commands.*

### Directory responsibilities

| Directory | Responsibility |
|---|---|
| `common/` | Shared tasks such as ServiceNow worknotes updates |
| `group_vars/` | Shared variables and protected credentials |
| `Linux_Server_prechecks/` | Linux pre-check automation |
| `playbooks/Linux/` | Standalone Linux operational playbooks |
| `playbooks/Windows/` | Standalone Windows operational playbooks |
| `Practice/Projects/` | Larger end-to-end automation projects |
| `roles/Linux/` | Reusable Linux automation roles |
| `roles/Windows/` | Reusable Windows automation roles |
| `inventory.yml` | Static inventory configuration, where applicable |

---

## 3. Shared Configuration and ServiceNow Integration

### 3.1 Shared variables

The `group_vars/all.yml` file contains common configuration, including ServiceNow endpoint details and shared task paths.

Sensitive information is stored separately in an encrypted vault file such as `group_vars/vault.yml` or in the existing secrets file used by a playbook.

Examples of sensitive values include:

- ServiceNow username and password.
- Windows administrator password.
- Linux user passwords used by password-management workflows.
- Database credentials used by the PostgreSQL project.

Use Ansible Vault or an approved secrets-management system. Do not commit plaintext credentials to source control.

### 3.2 Common ServiceNow task

```text
common/snow.yml
```

The shared task uses `ansible.builtin.uri` to send a REST API `PUT` request to the configured ServiceNow record and update its `work_notes` field using `snow_notes`.

The reviewed implementation uses:

- HTTP `PUT`.
- Basic authentication.
- A JSON request body.
- The configured ServiceNow URL and credentials.
- `work_notes` as the updated field.

Many playbooks delegate this task to `localhost`, allowing the Ansible control node to make the ServiceNow API request.

**Important:** The shared task uses `ignore_errors: yes`. Therefore, a playbook may continue even if the ServiceNow update fails. For production use, validate the HTTP response and handle notification failures explicitly.

---

# 4. Core Linux Automation Playbooks

The following playbooks are located under `playbooks/Linux/`.

## 4.1 Backup SSH Configuration

**File:** `backup_file.yml`

### Purpose
Fetches the SSH daemon configuration file from a target Linux server to the Ansible control node.

### Workflow
1. Checks connectivity to the target.
2. Validates the backup destination.
3. Fetches `/etc/ssh/sshd_config` using `ansible.builtin.fetch`.
4. Reports success or failure to ServiceNow.
5. Removes the fetched file in the `always` block.

### Main modules
`wait_for_connection`, `fetch`, `include_tasks`, `file`.

### Review notes
- The backup is temporary because the `always` block deletes it.
- With `flat: yes`, multiple hosts can write to the same destination filename and overwrite one another.
- The supplied code defines a `path` variable but uses a hardcoded source path.
- For a real backup workflow, use a persistent destination and preferably a host-specific filename.

## 4.2 Copy Linux Files

**File:** `copy_files.yml`

### Purpose
Copies the contents of `/var/log/` to a destination directory on the same managed Linux server.

### Workflow
1. Validates the destination directory input.
2. Copies files using `ansible.builtin.copy`.
3. Uses `remote_src: yes`, meaning the source is on the managed host.
4. Reports success or failure to ServiceNow.
5. Deletes the destination directory in the `always` block.

### Main modules
`assert`, `copy`, `include_tasks`, `file`.

### Review notes
- This is a copy between directories on the same remote server, not a transfer between VMs.
- The trailing slash in `/var/log/` copies the directory contents into the destination.
- The cleanup can delete existing data if the destination path is reused.

## 4.3 Delete Files Older Than 30 Days

**File:** `delete_files_older.yml`  
**Role:** `roles/Linux/delete_older_files_tmp/`

### Purpose
Demonstrates identifying and deleting files older than 30 days in a temporary test directory.

### Workflow
1. Checks connectivity.
2. Validates `dir_path`.
3. Creates a temporary test directory.
4. Creates sample files with an old modification timestamp.
5. Finds files older than 30 days.
6. Deletes matching files.
7. Reports success to ServiceNow.
8. Deletes the entire temporary directory in the `always` block.

### Main modules
`wait_for_connection`, `assert`, `file`, `find`, `set_fact`, `include_tasks`.

### Review notes
- The role sets sample-file timestamps to January 1, 2025.
- The `always` block removes the complete test directory, including files that were not selected by the age filter.
- The rescue section displays an error but does not send a failure worknote to ServiceNow.
- Treat this as a test workflow unless the cleanup behavior is intentionally changed.

## 4.4 Linux Directory Creation

**File:** `directory_creation.yml`

### Purpose
Creates a directory on a target Linux server and reports the result to ServiceNow.

### Workflow
1. Validates the target IP address and `directory_name`.
2. Adds the target dynamically to the `linux` inventory group.
3. Checks connectivity.
4. Creates the directory below `/var/tmp`.
5. Reports successful creation to ServiceNow when the task changes the target.
6. Reports failure through a rescue block.
7. Removes the directory in the `always` block when it was newly created.

### Main modules
`assert`, `add_host`, `wait_for_connection`, `file`, `include_tasks`.

### Review notes
- The directory is intentionally removed after creation if the task reports a change.
- The requested name is not restricted to a safe single directory name. Validate it to prevent unintended paths.
- The cleanup is appropriate for a temporary demonstration, not persistent directory provisioning.

## 4.5 Linux Disk Usage Threshold Check

**File:** `disk_usage.yml`

### Purpose
Checks filesystem utilization and reports filesystems whose usage meets or exceeds a supplied threshold.

### Workflow
1. Validates the target IP and `threshold`.
2. Adds the target to dynamic inventory.
3. Checks connectivity.
4. Runs `df -h` and uses `awk` to identify filesystems meeting the threshold.
5. Registers the matching filesystem devices in `Disk_critical`.
6. Reports the result to ServiceNow.

### Main modules
`assert`, `add_host`, `wait_for_connection`, `shell`, `include_tasks`.

### Review notes
- The shell command returns filesystem source names, not a complete structured report.
- Validate the threshold as a numeric percentage within an appropriate range.
- Safely validate or quote the threshold before inserting it into a shell command.
- In the supplied code, `delegate_to` is passed under `vars`; use the correct `apply` or task-level delegation mechanism.

## 4.6 List Linux Files Older Than Seven Days

**File:** `list_all_older_files_linux.yml`

### Purpose
Lists files older than seven days in a user-specified directory and reports their names to ServiceNow.

### Workflow
1. Checks target connectivity.
2. Validates `directory_path`.
3. Uses `ansible.builtin.find` with `age: 7d`.
4. Registers the matching file details.
5. Extracts basenames from the full paths.
6. Sends the list to ServiceNow.

### Main modules
`wait_for_connection`, `assert`, `find`, `set_fact`, `include_tasks`.

### Review notes
- This playbook lists files; it does not delete them.
- Consider setting `file_type: file` if directories should not be included.
- The rescue block only displays a generic error message.

## 4.7 Restart Linux Services

**File:** `restart_service.yml`

### Purpose
Restarts one or more Linux services and reports the outcome.

### Workflow
1. Checks connectivity.
2. Validates the `services` input.
3. Converts a comma-separated string into a list, or accepts an existing list.
4. Loops through the services using `ansible.builtin.service`.
5. Restarts each service with privilege escalation.
6. Reports success to ServiceNow.
7. If the block fails, processes registered loop results to build success and failure lists.
8. Reports the results to ServiceNow.

### Main modules
`assert`, `set_fact`, `service`, `include_tasks`.

### Review notes
- Verify that `service_restart_result` is available if a failure occurs before the loop completes.
- Consider reporting each service's final state rather than relying only on task messages.
- A failure in the ServiceNow notification task can also trigger the rescue block.

## 4.8 RPM / Package Inventory

**File:** `RPM_Extract.yml`  
**Role:** `roles/Linux/RPM_extract/`

### Purpose
Collects installed package facts and reports the package count and names to ServiceNow.

### Workflow
1. Checks connectivity.
2. Gathers package facts using `ansible.builtin.package_facts`.
3. Uses automatic package-manager detection.
4. Extracts the number of package entries.
5. Reports the count and package names to ServiceNow.

### Main modules
`wait_for_connection`, `package_facts`, `set_fact`, `include_tasks`.

### Review notes
- The supplied variable is named `RMP_packages_count`; consider correcting the typo to `RPM_packages_count`.
- `package_facts` uses the detected package manager. Do not assume every returned package was installed specifically through RPM.
- Verify the relative path used to include the common ServiceNow task from the role.

## 4.9 Show Existing Linux Users

**File:** `show_existing_users.yml`

### Purpose
Retrieves all users from the Linux passwd database and reports the usernames to ServiceNow.

### Workflow
1. Checks connectivity.
2. Uses `ansible.builtin.getent` against the passwd database.
3. Extracts usernames from the returned facts.
4. Sends the list to ServiceNow.

### Main modules
`wait_for_connection`, `getent`, `set_fact`, `include_tasks`.

### Review notes
- The playbook is read-only with respect to user accounts.
- The supplied success notification task name incorrectly refers to a connection failure; update the task name to describe the user inventory report.

## 4.10 Linux Volume Group Capacity

**File:** `size_of_volume_group.yml`

### Purpose
Retrieves total and free capacity for Linux Volume Groups and reports the information to ServiceNow.

### Workflow
1. Checks connectivity.
2. Executes `vgs` with privilege escalation.
3. Removes the header row from the output.
4. Splits each row into fields.
5. Extracts the VG name, total capacity, and free capacity.
6. Builds a structured list in `parsed_vgs`.
7. Reports the VG details to ServiceNow.

### Main modules
`wait_for_connection`, `command`, `set_fact`, `include_tasks`.

### Review notes
- Parsing depends on the default `vgs` output column order and formatting.
- Prefer explicit `vgs` output options and selected fields for reliable parsing.
- The rescue block only displays an error; it does not send a failure notification.

## 4.11 Update Linux User Password

**File:** `update_linux_password.yml`  
**Role:** `roles/Linux/update_linux_password/`

### Purpose
Checks whether a Linux user exists and updates that user's password.

### Workflow
1. Validates the target IP and username.
2. Adds the target to dynamic inventory.
3. Includes the password-update role.
4. Checks connectivity.
5. Uses `getent` to verify the account.
6. Updates the password using a SHA-512 password hash.
7. Reports success to ServiceNow.

### Main modules
`assert`, `add_host`, `wait_for_connection`, `getent`, `user`, `password_hash`, `include_tasks`.

### Review notes
- The initial username assertion should also check that `user_name` is defined before evaluating its length.
- The rescue message says the user was not found, but unrelated errors can also reach the rescue block.
- The role includes the common ServiceNow task directly instead of using the shared `snow_path` variable.
- Never expose plaintext passwords in task output or source control.

## 4.12 Linux User Creation

**File:** `user_creation_linux.yml`  
**Role:** `roles/Linux/linux_user_creation/`

### Purpose
Creates a Linux user using a configured default password and reports the result.

### Workflow
1. Validates `user_creation_name`.
2. Checks connectivity.
3. Uses `getent` to check whether the user exists.
4. Fails if the account already exists.
5. Creates the user using `ansible.builtin.user`.
6. Hashes the configured password using SHA-512.
7. Reports success to ServiceNow.
8. Removes the user in the `always` block.

### Main modules
`assert`, `wait_for_connection`, `getent`, `user`, `password_hash`, `include_tasks`.

### Review notes
- The `always` block deletes the account even after successful creation.
- The rescue message says the user already exists, but other failures can also reach that block.
- The current implementation behaves like a temporary user-creation test rather than persistent account provisioning.

## 4.13 Linux User Existence Check

**File:** `user_existence_check.yml`

### Purpose
Checks whether a supplied Linux username exists and reports the result.

### Workflow
1. Checks connectivity.
2. Validates `user_name`.
3. Retrieves passwd database entries using `getent`.
4. Checks whether the username exists in the returned facts.
5. Sets `user_found` to `User Exists` or `User not exists`.
6. Reports the result to ServiceNow.

### Main modules
`wait_for_connection`, `assert`, `getent`, `set_fact`, `include_tasks`.

### Review notes
- This playbook does not create, modify, or delete user accounts.
- It retrieves the passwd database before checking the requested username.
- A targeted `getent` lookup can be considered if only one account needs to be checked.

---

# 5. Core Windows Automation Playbooks

The following playbooks are located under `playbooks/Windows/`.

## 5.1 Windows C: Drive Free-Space Check

**File:** `check_size_of_c_drive.yml`

### Purpose
Retrieves free space from the Windows C: drive and reports the result to ServiceNow.

### Workflow
1. Checks WinRM connectivity.
2. Validates the ServiceNow task identifier.
3. Executes PowerShell `Get-PSDrive C`.
4. Registers the free-space output.
5. Converts the result to GB and rounds it.
6. Reports the result to ServiceNow.

### Main modules
`wait_for_connection`, `assert`, `win_shell`, `set_fact`, `include_tasks`.

### Review notes
- The calculation depends on the actual PowerShell output structure and selected `stdout_lines` index.
- The supplied rescue include path contained a malformed Jinja expression for `snow_path`.
- A failed connection is not reported to ServiceNow in the same way as later block failures.
- Prefer structured PowerShell output rather than parsing formatted table output.

## 5.2 Windows Directory Creation

**File:** `directory_creation.yml`

### Purpose
Creates a directory on a target Windows server and reports the result.

### Workflow
1. Validates the target IP and directory input.
2. Adds the Windows host dynamically.
3. Checks WinRM connectivity.
4. Validates the requested directory path.
5. Creates the directory using `win_file`.
6. Sends success or failure worknotes to ServiceNow.
7. Removes the directory in the `always` block when the creation task reports a change.

### Main modules
`assert`, `add_host`, `wait_for_connection`, `win_file`, `include_tasks`.

### Review notes
- The `always` block can remove the newly created directory and its contents.
- Validate the requested path to prevent unintended deletion.
- The workflow is suitable as a temporary directory-creation demonstration, not persistent directory provisioning without changing cleanup behavior.

## 5.3 Windows Local Group Creation

**File:** `group_creation.yml`

### Purpose
Checks whether a local Windows group exists and creates it if it does not.

### Workflow
1. Checks WinRM connectivity.
2. Validates `group_name`.
3. Checks the group using `win_group` in check mode.
4. Fails if the group already exists.
5. Creates the group.
6. Reports the result to ServiceNow.

### Main modules
`wait_for_connection`, `assert`, `win_group`, `include_tasks`.

### Review notes
- `win_group` manages local Windows groups, not Active Directory domain groups.
- An existing group is rejected before the creation block, so it may not generate the same ServiceNow failure notification.
- The rescue block may also catch a ServiceNow notification failure.

## 5.4 Windows Installed Package Inventory

**File:** `list_all_installed_packages.yml`

### Purpose
Retrieves installed package names from a Windows server and reports them to ServiceNow.

### Workflow
1. Checks WinRM connectivity.
2. Executes PowerShell `Get-Package`.
3. Extracts package names.
4. Registers the output.
5. Reports the package count and package names to ServiceNow.

### Main modules
`wait_for_connection`, `win_shell`, `set_fact`, `include_tasks`.

### Review notes
- `Get-Package` reports packages exposed through PowerShell PackageManagement providers; it is not a complete inventory of every installed Windows application.
- Consider handling an empty result explicitly.
- Use an appropriate registry or software-inventory approach if complete application inventory is required.

## 5.5 Windows Running Services Inventory

**File:** `list_all_running_process.yml`  
**Role:** `roles/Windows/list_all_running_processes/`

### Purpose
Retrieves Windows services currently in the started state and reports the information to ServiceNow.

### Workflow
1. Validates the target IP.
2. Adds the Windows host dynamically.
3. Waits for WinRM connectivity.
4. Uses `ansible.windows.win_service_info` to retrieve service information.
5. Filters services whose state is `started`.
6. Sends the resulting information to ServiceNow.

### Main modules
`assert`, `add_host`, `wait_for_connection`, `win_service_info`, `set_fact`, `include_tasks`.

### Review notes
- Despite the playbook name referring to processes, the implementation retrieves **services**, not running processes.
- The supplied `add_host` task uses `group:`; Ansible expects `groups:`.
- The WinRM certificate-validation variable was misspelled. The expected name is `ansible_winrm_server_cert_validation`.
- Update task names and documentation to describe Windows services accurately.

## 5.6 Windows Spooler / Service Restart

**File:** `spooler_restart.yml`

### Purpose
Restarts a specified Windows service and reports the result.

### Workflow
1. Checks WinRM connectivity.
2. Validates `service_name`.
3. Restarts the requested service using `ansible.windows.win_service`.
4. Reports success to ServiceNow.
5. Captures failure information and reports it.

### Main modules
`wait_for_connection`, `assert`, `win_service`, `include_tasks`.

### Review notes
- The implementation is generic because the service name is supplied as a variable, although the playbook is named for Spooler.
- Consider checking service existence before attempting the restart.
- Review the supplied `include_tasks` variable placement and ensure task variables are passed at the correct level.

## 5.7 Windows User Creation

**File:** `user_creation.yml`

### Purpose
Checks whether a Windows local user exists, creates the user if absent, reports the result, and then removes the user.

### Workflow
1. Establishes WinRM connectivity.
2. Checks the requested username.
3. Queries the account using `win_user`.
4. Fails if the account already exists.
5. Creates the account using the configured default password.
6. Reports the result to ServiceNow.
7. Removes the account in the `always` block.

### Main modules
`wait_for_connection`, `win_user`, `assert`, `include_tasks`.

### Review notes
- The `always` block deletes the user even after successful creation. This makes the workflow a temporary user-creation test rather than persistent account provisioning.
- The rescue message says the user already exists, but unrelated failures can also reach that block.
- Ensure connectivity failure handling terminates execution before subsequent user-management tasks run.

## 5.8 WinZip Installation

**File:** `winzip_install.yml`  
**Role:** `roles/Windows/install_winzip/`

### Purpose
Installs WinZip on a target Windows server using a downloaded MSI package.

### Workflow
1. Validates the target IP and role-related input.
2. Adds the target server to dynamic Windows inventory.
3. Establishes WinRM connectivity.
4. Creates a temporary download directory.
5. Downloads the WinZip MSI package.
6. Installs the MSI silently using `/qn /norestart`.
7. Reports installation success or failure to ServiceNow.
8. Removes the downloaded MSI in the `always` block.

### Main modules
`add_host`, `wait_for_connection`, `win_file`, `win_get_url`, `win_package`, `include_tasks`.

### Review notes
- Verify where WinRM credentials are supplied because credential fields in the reviewed dynamic host configuration were commented out.
- The downloaded MSI is removed after execution.
- Confirm the download URL and package integrity before production use.

---

# 6. Practice Projects

The following projects are located under `Practice/Projects/`. They are larger workflows that combine multiple tasks and, in several cases, reusable roles.

## 6.1 Linux Compression and Disk Remediation

**Directory:** `Practice/Projects/compression/`

### Files

```text
compression/
├── calling.yml
├── pre_checks.yml
├── check_disk_space.yml
└── remediation.yml
```

### Purpose
Monitors filesystem utilization and archives files older than 30 days when the configured utilization threshold is reached.

### Inputs

| Variable | Description |
|---|---|
| `ip_addr` | Target Linux IPv4 address |
| `dir_path` | Directory to monitor and search |
| `threshold` | Disk utilization threshold percentage |

### Workflow
1. Validates the IP address, directory path, and threshold.
2. Dynamically adds the Linux host.
3. Checks connectivity.
4. Measures filesystem usage for `dir_path`.
5. If usage is below the threshold, reports `System Healthy` and ends the play.
6. If usage reaches the threshold, searches for files older than 30 days.
7. Builds a list of matching file paths.
8. Creates a compressed archive at `/tmp/logs_backup.tar.gz`.
9. Searches `/tmp` for `.gz` files older than 60 days.
10. Deletes those older archives.
11. Checks disk usage again.
12. Reports remediation success or escalation requirement to ServiceNow.

### Main components
`assert`, `shell`, `find`, `set_fact`, `community.general.archive`, `file`, ServiceNow integration.

### Review notes
- The archive task uses `remove: false`, so source files are retained.
- The archive destination is fixed and may be reused on later executions.
- The cleanup searches all `.gz` files under `/tmp`, not only archives created by this project. It can delete unrelated files.
- The threshold is checked for presence but not fully validated as a numeric percentage.
- The post-remediation disk check is important because archive creation alone does not guarantee sufficient space has been recovered.

## 6.2 Docker and PostgreSQL Setup

**Directory:** `Practice/Projects/DockerSetup/`

### Files

```text
DockerSetup/
├── calling.yml
└── Docker_postgres/
    └── tasks/
        ├── main.yml
        ├── docker-setup.yml
        └── postgres.yml
```

### Purpose
Installs Docker on a supported Ubuntu server, configures the Docker repository, launches PostgreSQL with persistent storage, creates a database table, inserts sample records, and tests data persistence across a container restart.

### Workflow

**Host preparation**
1. Validates the target IPv4 address.
2. Adds the target to `dynamic_VM`.
3. Configures SSH access using the `ansible` account.
4. Checks connectivity and gathers system facts.
5. Verifies that the target distribution is Ubuntu.

**Docker setup**
1. Installs dependencies.
2. Creates `/etc/apt/keyrings`.
3. Downloads and dearmors the Docker GPG key.
4. Maps the system architecture to the Docker repository architecture.
5. Adds the official Docker APT repository.
6. Installs Docker and its required tools.
7. Adds the configured user to the Docker group.
8. Resets the connection so the group membership change can take effect.

**PostgreSQL deployment**
1. Installs `python3-psycopg2`.
2. Pulls the configured PostgreSQL image.
3. Creates a Docker volume.
4. Starts the PostgreSQL container and maps port 5432.
5. Configures database credentials and database name.
6. Waits for port 5432.
7. Creates an `employees` table.
8. Inserts sample employee records.
9. Stops and restarts the container.
10. Queries the table to verify data persistence.
11. Stops the container.
12. Reports completion to ServiceNow.

### Main components
`apt`, `apt_repository`, `file`, `shell`, `user`, `setup`, `community.docker.docker_image`, `docker_volume`, `docker_container`, `community.postgresql.postgresql_query`.

### Review notes
- Verify that `dependecies`, `docker_requirements`, `image_name`, `volume_name`, `container_name`, `db_user`, `db_pass`, and `db_name` are defined in the role variable files.
- Verify the PostgreSQL data mount path. The official image commonly uses `/var/lib/postgresql/data`; the supplied path is `/var/lib/postgres/data`.
- The container is stopped at the end of the supplied workflow. This is suitable for a persistence demonstration, not a continuously available database.
- The sample insert runs on every execution and may create duplicate records.
- Protect `db_pass` using Ansible Vault or an approved secrets manager.

## 6.3 SSH Configuration Drift Detection and Remediation

**Directory:** `Practice/Projects/Drift_Detection_Remediation_sshd/`  
**Main playbook:** `site.yml`

### Purpose
Compares the SSH configuration on a target Linux server with a golden configuration file on the Ansible control node. If the checksums differ, it attempts to restore the target configuration.

### Inputs

| Variable | Description |
|---|---|
| `ip_addr` | Target Linux IPv4 address |
| `file_path` | Absolute path of the golden `sshd_config` on the control node |

### Workflow
1. Validates the target IP and golden configuration path.
2. Checks that the golden file exists on the control node.
3. Creates dynamic inventory.
4. Checks target connectivity.
5. Calculates the golden file MD5 checksum.
6. Calculates the target `/etc/ssh/sshd_config` checksum.
7. Compares the checksums.
8. If they match, reports that both files are the same and ends the play.
9. If they differ, backs up the target configuration to `/tmp/sshd_config`.
10. Copies the golden configuration to `/etc/ssh/sshd_config`.
11. Attempts to restore the backup if the copy fails.
12. Restarts `sshd`.
13. Executes the supplied final operations in the `always` block.

### Main components
`assert`, `stat`, `add_host`, `wait_for_connection`, `copy`, `service`, checksum comparison, ServiceNow integration.

### Review notes

**Critical:** The supplied `always` block copies `/etc/ssh/ssh_tmp_operation` over `/etc/ssh/sshd_config` unconditionally. This can overwrite the golden configuration or restored backup. Correct this before production use.

Additional improvements:
- Validate the candidate configuration with `sshd -t` before restarting the service.
- Consider SHA-256 instead of MD5.
- Use timestamped backups.
- Ensure connection-failure handling stops subsequent tasks.
- Report remediation and restart outcomes to ServiceNow.
- Verify file ownership and permissions.

## 6.4 Linux Logical Volume Monitoring and Automated Expansion

**Directory:** `Practice/Projects/logical_volume/`

### Files

```text
logical_volume/
├── calling.yml
└── logical_volume_role/
    └── tasks/
        ├── main.yml
        ├── check_connectivity.yml
        ├── analyze_disks.yml
        ├── process_remediation.yml
        └── remediate_dynamic.yml
```

### Purpose
Identifies filesystems with less than 10% available capacity and attempts to extend the corresponding LVM logical volumes.

### Inputs

| Variable | Description |
|---|---|
| `ip_addr` | Target Linux IPv4 address |
| `add_size` | Additional LV capacity, for example `5G` |

### Workflow
1. Validates the IP address and requested expansion size.
2. Creates dynamic inventory.
3. Invokes `logical_volume_role`.
4. Checks connectivity.
5. Gathers Linux and LVM facts.
6. Identifies filesystems with less than 10% available space.
7. If no critical filesystems are found, reports a healthy status.
8. If critical filesystems are found, reports their devices, mount points, and utilization.
9. Processes each critical filesystem.
10. Extracts VG and LV names from the device-mapper path.
11. Checks available VG capacity.
12. Reports insufficient capacity and ends the play if the requested expansion cannot be allocated.
13. Reports pre-remediation storage information.
14. Extends the LV using `community.general.lvol` with `resizefs: true`.
15. Gathers fresh facts.
16. Retrieves remaining VG capacity and updated filesystem statistics.
17. Reports remediation results to ServiceNow.

### Main components
`setup`, `set_fact`, `include_tasks`, `wait_for_connection`, `community.general.lvol`, `ansible_mounts`, `ansible_lvm.vgs`, ServiceNow integration.

### Review notes
- The detection logic is based on less than 10% available space.
- The VG/LV extraction uses a simple hyphen split and is not robust for all LVM names.
- The capacity comparison assumes GB values and should normalize units.
- Only device paths containing `mapper` enter the remediation task.
- `meta: end_play` on insufficient capacity stops the whole play, not only the current disk iteration.
- Verify role-relative task include paths.
- The remediation rescue currently displays an error but does not explicitly report it to ServiceNow.

## 6.5 Windows Patching with Reboot Management

**Directory:** `Practice/Projects/Windows_Patching/`  
**Main playbook:** `calling.yml`

### Purpose
Searches for and installs Windows Critical and Security updates, performs a controlled reboot, checks a critical service, and reports the result to ServiceNow.

### Inputs

| Variable | Description |
|---|---|
| `ip_addr` | Target Windows IPv4 address |
| `windows_admin_pass` | Windows administrator password from the encrypted vault |

### Workflow
1. Validates the target IP address.
2. Adds the Windows server to dynamic inventory.
3. Configures WinRM over NTLM on port 5985.
4. Checks connectivity.
5. Searches for Critical Updates and Security Updates.
6. Converts the filtered update dictionary into a list.
7. If no updates are available, reports that the server is up to date and ends the play.
8. Extracts KB-related values into a comma-separated string.
9. Installs updates with `reboot: false`.
10. Reports installation completion and reboot initiation.
11. Initiates a controlled reboot.
12. Checks whether the Windows Print Spooler service is running.
13. Reports success or post-installation failure to ServiceNow.

### Main components
`assert`, `add_host`, `wait_for_connection`, `ansible.windows.win_updates`, `ansible.windows.win_service`, `set_fact`, WinRM, ServiceNow integration.

### Review notes
- `kb_aggregate_string` collects KB-related values; it does not calculate a numeric total update size.
- Verify the returned update structure contains the assumed `value.kb` field.
- A dedicated `ansible.windows.win_reboot` task is generally clearer for reboot-only operations.
- The post-reboot check validates only the Print Spooler service.
- Review the WinRM certificate-validation setting for production.

## 6.6 Linux and Windows Server Hardening

**Directory:** `Practice/Projects/Server_Hardening/`

### Files

```text
Server_Hardening/
├── playbooks/
│   ├── site_hardening.yml
│   ├── 01_validate_and_discover.yml
│   └── 02_apply_hardening.yml
│
└── roles/
    ├── Linux_server_hardening/
    │   └── tasks/
    │       ├── main.yml
    │       └── compliance_percentage.yml
    │
    └── Windows_server_hardening/
        └── tasks/
            └── main.yml
```

### Purpose
Provides one orchestration workflow for Linux and Windows security hardening. It supports STANDARD and STRICT baselines and JSON or CSV report formats.

### Inputs

| Variable | Description | Accepted values |
|---|---|---|
| `ip_addr` | Target server IPv4 address | Valid IPv4 |
| `baseline` | Security baseline | `STANDARD`, `STRICT` |
| `report_format` | Compliance report format | `JSON`, `CSV` |

### Overall workflow
1. Validates IP address, baseline, and report format.
2. Checks SSH port 22.
3. If SSH is unavailable, checks WinRM port 5985.
4. Adds the server to dynamic inventory.
5. Checks remote connectivity.
6. Gathers operating system facts.
7. Invokes the Linux or Windows hardening role based on the discovered OS.
8. Calculates compliance.
9. Applies required security settings.
10. Generates a compliance report.
11. Updates ServiceNow.

### Linux hardening

The Linux role reads:

- `/etc/login.defs`
- `/etc/security/pwquality.conf`

It evaluates:
- Minimum password length.
- Maximum password age.
- Minimum password character classes.
- Maximum repeated password characters.

It calculates a pre-remediation compliance percentage, updates non-compliant settings, reads the settings again, and calculates the post-remediation percentage. It generates a report using the selected JSON or CSV Jinja2 template.

### Windows hardening

The Windows role configures:
- Password history.
- Minimum password length.
- Maximum password age.
- Minimum password age.
- Password complexity.
- Local group membership.
- RDP firewall access.
- CredSSP server role disablement.

It records success or failure for four hardening blocks and calculates a compliance percentage.

### Baseline values

| Setting | STANDARD | STRICT |
|---|---:|---:|
| Password history | 8 | 24 |
| Minimum password length | 8 | 14 |
| Maximum password age | 180 days | 90 days |
| Minimum password age | 0 days | 1 day |
| RDP remote IP scope | Any | `***.***.1.0/24` |
| RDP firewall profile | Public | Private |

### Main components
`assert`, `wait_for`, `add_host`, `wait_for_connection`, `setup`, `include_role`, `slurp`, `lineinfile`, `community.windows.win_security_policy`, `win_shell`, `win_group_membership`, `community.windows.win_firewall_rule`, `template`, Jinja2, ServiceNow integration.

### Review notes

**Critical:** The Windows role removes the `Secure-RDP-IN-TCP` firewall rule in an `always` block immediately after attempting to configure it. This defeats the intended persistent RDP firewall configuration.

Additional improvements:
- The Linux `maxrepeat` compliance comparison should generally use `<=`, because the setting is a maximum allowed repetition count.
- Validate missing or commented Linux password configuration lines before using `first` or `last`.
- Verify effective Windows security settings after applying them.
- Derive the report extension from the selected format instead of always using `.ext`.
- Handle cases where both SSH and WinRM ports are accessible.
- Confirm the strict RDP subnet matches the actual administrative network.
- Add detailed ServiceNow failure reporting for hardening failures.

---

# 7. Common Ansible Patterns Used

## 7.1 Dynamic inventory

Many playbooks start with a localhost play to validate inputs and add the target at runtime using:

```yaml
ansible.builtin.add_host:
```

This is useful when target IP addresses are supplied through AWX surveys or extra variables.

## 7.2 Connectivity checks

Linux and Windows workflows use:

```yaml
ansible.builtin.wait_for_connection:
```

For initial port discovery, the projects also use:

```yaml
ansible.builtin.wait_for:
```

## 7.3 Error handling

The repository uses:

```yaml
block:
rescue:
always:
```

| Section | Responsibility |
|---|---|
| `block` | Executes the main operation |
| `rescue` | Handles failures from the block |
| `always` | Executes final tasks regardless of block success or failure |

Be careful with destructive operations in `always` sections because they also execute after successful operations.

## 7.4 Roles and reusable task files

Larger workflows are split into roles and task files to improve reuse and maintainability.

Examples include:
- Linux user creation.
- Linux password update.
- RPM/package inventory.
- Windows WinZip installation.
- Windows running-service inventory.
- Windows user creation.
- Docker and PostgreSQL deployment.
- Logical-volume remediation.
- Linux and Windows server hardening.

## 7.5 Jinja2 and Ansible filters

The reviewed code uses filters such as:

`trim`, `length`, `int`, `float`, `default`, `basename`, `split`, `map`, `flatten`, `join`, `dict2items`, `select`, `selectattr`, `reject`, `b64decode`, `password_hash`, and `round`.

These support input validation, data extraction, calculations, and report generation.

---

# 8. Collections and Dependencies

The reviewed projects use modules from these collections:

| Collection | Example modules |
|---|---|
| `ansible.windows` | `win_updates`, `win_service`, `win_package`, `win_group_membership`, `win_shell` |
| `community.windows` | `win_security_policy`, `win_firewall_rule` |
| `community.general` | `archive`, `lvol` |
| `community.docker` | `docker_image`, `docker_volume`, `docker_container` |
| `community.postgresql` | `postgresql_query` |
| `ansible.utils` | `ipv4` |

Install and pin the collection versions required by the projects being executed. Validate the dependency set in a controlled environment.

---

# 9. Production Readiness Checklist

The examples are useful for learning and demonstrations. Before production execution, review the following areas.

## Security
- [ ] Store credentials in Ansible Vault or an approved secrets manager.
- [ ] Avoid printing secrets in debug output.
- [ ] Review WinRM authentication and certificate validation.
- [ ] Use least-privilege accounts wherever possible.
- [ ] Validate user-supplied paths and shell parameters.
- [ ] Review password hashing and password policy enforcement.

## Reliability
- [ ] Validate required inputs, data types, and accepted values.
- [ ] Handle missing or empty registered variables.
- [ ] Avoid fragile parsing of formatted command output.
- [ ] Use structured command output where possible.
- [ ] Validate configuration files before restarting critical services.
- [ ] Add explicit rollback procedures for risky changes.
- [ ] Ensure failures do not unexpectedly terminate unrelated work.

## Idempotency and data safety
- [ ] Ensure repeated executions do not create duplicate records or resources.
- [ ] Prefer state-based Ansible modules.
- [ ] Avoid unconditional destructive cleanup.
- [ ] Preserve existing data unless deletion is explicitly required.
- [ ] Use unique or timestamped backup paths.

## Observability and reporting
- [ ] Report both success and failure to ServiceNow.
- [ ] Validate ServiceNow HTTP response codes.
- [ ] Include useful execution details in worknotes.
- [ ] Generate reports with correct file extensions.
- [ ] Verify report content before declaring success.
- [ ] Store reports in a persistent location if they must be retained.

## Testing
- [ ] Test on non-production Linux and Windows servers first.
- [ ] Test connectivity failure scenarios.
- [ ] Test missing and invalid inputs.
- [ ] Test already-compliant and non-compliant scenarios.
- [ ] Test insufficient LVM capacity.
- [ ] Test service restart failure and rollback behavior.
- [ ] Test repeat execution to verify idempotency.

---

# 10. Skills Demonstrated

| Area | Demonstrated capabilities |
|---|---|
| Ansible fundamentals | Playbooks, tasks, variables, facts, filters |
| Dynamic inventory | Runtime host creation and connection configuration |
| Role development | Reusable Linux and Windows roles |
| Linux administration | Files, directories, users, services, packages |
| Windows administration | Users, groups, packages, services, WinRM |
| Storage management | Disk usage, Volume Groups, Logical Volumes |
| Automated remediation | File archiving, cleanup, LVM expansion |
| DevOps | Docker installation and PostgreSQL container deployment |
| Configuration management | Golden configuration comparison and deployment |
| Security | Linux and Windows security hardening |
| Patching | Windows update discovery, installation, and reboot |
| Reporting | Compliance percentage and JSON/CSV templates |
| Integration | ServiceNow REST API worknotes updates |
| Reliability | Error handling, rescue blocks, rollback attempts, post-change checks |

---

# 11. Conclusion

This repository demonstrates Ansible automation across Linux and Windows environments, from individual operational tasks to larger infrastructure projects.

The core playbooks cover common system-administration activities such as file operations, user management, service restarts, package inventory, and storage reporting.

The practice projects extend these foundations into end-to-end workflows:

1. **Compression and disk remediation** — detects high disk utilization, archives older files, and checks the result.
2. **Docker and PostgreSQL** — installs Docker, deploys PostgreSQL with persistent storage, and tests data persistence.
3. **SSH drift detection** — compares target SSH configuration against a golden configuration and attempts remediation.
4. **Logical-volume expansion** — detects critical filesystems and extends eligible LVM logical volumes.
5. **Windows patching** — discovers and installs critical/security updates, manages reboot, and validates a service.
6. **Server hardening** — applies Linux or Windows security baselines, calculates compliance, and generates reports.

Together, these use cases demonstrate how Ansible can support day-to-day administration as well as larger infrastructure operations, configuration management, security, and automated remediation.

**note:** This is a training and implementation portfolio.