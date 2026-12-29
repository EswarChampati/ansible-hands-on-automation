# Linux and Windows Server Hardening Automation

## 1. Overview

This Ansible use case automates security hardening and compliance assessment for Linux and Windows servers.

The automation supports two security baselines:

- **STANDARD** – Applies the standard security configuration.
- **STRICT** – Applies more restrictive security settings.

It also supports two compliance report formats:

- JSON
- CSV

The automation discovers the target operating system by checking the availability of SSH and WinRM ports.

Based on the discovered connection type, the appropriate hardening role is executed.

### Key capabilities

- Target IP address validation.
- Report format and security baseline validation.
- Automatic operating system discovery through network port checks.
- Dynamic inventory creation.
- Linux password policy hardening.
- Windows password complexity and history hardening.
- Windows local group membership management.
- Remote Desktop Protocol (RDP) firewall configuration.
- CredSSP disablement.
- Pre- and post-remediation Linux compliance assessment.
- Windows compliance assessment.
- Compliance report generation.
- ServiceNow worknotes integration.

## 2. Project Structure

```text
Practice/
└── Projects/
    └── Server_Hardening/
        ├── playbooks/
        │   ├── site_hardening.yml
        │   ├── 01_validate_and_discover.yml
        │   └── 02_apply_hardening.yml
        │
        ├── roles/
        │   ├── Linux_server_hardening/
        │   │   ├── tasks/
        │   │   │   ├── main.yml
        │   │   │   └── compliance_percentage.yml
        │   │   ├── templates/
        │   │   ├── defaults/
        │   │   ├── vars/
        │   │   └── README.md
        │   │
        │   └── Windows_server_hardening/
        │       ├── tasks/
        │       │   └── main.yml
        │       ├── templates/
        │       ├── defaults/
        │       ├── vars/
        │       └── README.md
        │
        └── README.md
```

### File Responsibilities

| File | Responsibility |
|---|---|
| `site_hardening.yml` | Main orchestration playbook |
| `01_validate_and_discover.yml` | Validates inputs, checks SSH/WinRM ports, and creates dynamic inventory |
| `02_apply_hardening.yml` | Checks connectivity, gathers facts, and invokes the OS-specific role |
| `Linux_server_hardening/tasks/main.yml` | Controls Linux compliance assessment and remediation |
| `Linux_server_hardening/tasks/compliance_percentage.yml` | Reads Linux password policies and calculates compliance |
| `Windows_server_hardening/tasks/main.yml` | Applies Windows security policies and calculates compliance |

## 3. Mandatory Inputs

The following variables are expected through the Ansible execution environment, such as AWX surveys or extra variables.

| Variable | Description | Example |
|---|---|---|
| `ip_addr` | Target server IPv4 address | `***.***.1.10` |
| `report_format` | Desired compliance report format | `JSON` or `CSV` |
| `baseline` | Security baseline to apply | `STANDARD` or `STRICT` |

### Credentials

| Variable | Description |
|---|---|
| `windows_admin_pass` | Windows Administrator password stored in the encrypted vault |
| Linux connection credentials | Credentials or SSH authentication configuration required for the target Linux server |

### Supported values

**Report formats**

```yaml
required_report_format:
  - JSON
  - CSV
```

**Security baselines**

```yaml
required_baseline:
  - STANDARD
  - STRICT
```

Input comparisons are case-insensitive because the playbook converts the supplied values to uppercase.

## 4. Internal Variables

### Discovery variables

| Variable | Description |
|---|---|
| `required_report_format` | Allowed report formats |
| `required_baseline` | Allowed security baselines |
| `check_ssh_result` | Result of the SSH port availability check |
| `check_winrm_result` | Result of the WinRM port availability check |
| `file_status` | Not used in this project |
| `Dynamic_inventory` | Dynamically created inventory group |

### Linux role variables

| Variable | Description |
|---|---|
| `Password_login_details` | Contents of `/etc/login.defs` |
| `Password_quality_details` | Contents of `/etc/security/pwquality.conf` |
| `found_minimum_pass_length` | Existing minimum password length |
| `found_maximum_pass_expiry` | Existing maximum password expiry |
| `found_password_class` | Existing minimum password character classes |
| `found_password_max_repeat` | Existing maximum repeated characters |
| `compliance_results` | List of Linux compliance check results |
| `compilance_percentage` | Calculated Linux compliance percentage |
| `pre_remediation_score` | Compliance percentage before remediation |
| `post_remediation_score` | Compliance percentage after remediation |
| `pre_compliance_results` | Compliance results before remediation |
| `post_compliance_results` | Compliance results after remediation |
| `file_name` | Generated report file path |

### Windows role variables

| Variable | STANDARD | STRICT |
|---|---:|---:|
| `password_history` | 8 | 24 |
| `min_length` | 8 | 14 |
| `max_age` | 180 | 90 |
| `min_age` | 0 | 1 |
| `rdp_scope` | `any` | `***.***.1.0/24` |

Additional internal variables:

| Variable | Description |
|---|---|
| `admin_group_name` | Local Administrators group name resolved through its SID |
| `password_complexity` | Password policy application status |
| `group_membership` | Group membership configuration status |
| `rdp_enabled` | RDP firewall configuration status |
| `disabled_credssp` | CredSSP disablement status |
| `compliance_report` | Four Windows hardening check results |
| `compliance_percentage` | Calculated Windows compliance percentage |
| `file_name` | Generated report file path |

## 5. Overall Execution Architecture

The main orchestration playbook is:

`site_hardening.yml`

It imports two playbooks sequentially:

```yaml
- name: Orchestrate - Step 1 validation and Discovery
  import_playbook: 01_validate_and_discover.yml

- name: Orchestrate - Step 2 Apply hardening
  import_playbook: 02_apply_hardening.yml
```

The overall workflow is:

```text
site_hardening.yml
        |
        v
01_validate_and_discover.yml
        |
        v
Validate Inputs
        |
        v
Check SSH and WinRM Ports
        |
        v
Create Dynamic Inventory
        |
        v
02_apply_hardening.yml
        |
        v
Check Connectivity
        |
        v
Gather System Facts
        |
        v
Identify Operating System
        |
        +---------------------+
        |                     |
        v                     v
   Linux Server         Windows Server
        |                     |
        v                     v
 Linux Hardening       Windows Hardening
        |                     |
        v                     v
 Compliance Check      Security Policy Setup
        |                     |
        v                     v
 Linux Remediation     Windows Configuration
        |                     |
        v                     v
 Post-Remediation      Windows Compliance
 Compliance Check      Calculation
        |                     |
        +----------+----------+
                   |
                   v
           Generate Report
                   |
                   v
          Update ServiceNow
```

## 6. Step 1 – Validation and Operating System Discovery

**File:** `playbooks/01_validate_and_discover.yml`

### 6.1 Input validation

The first play executes on localhost.

It validates three mandatory inputs:

1. Target IP address.
2. Report format.
3. Security baseline.

The IP address is validated using:

```yaml
ip_addr | ansible.utils.ipv4
```

The report format is checked against:

```yaml
['JSON', 'CSV']
```

The security baseline is checked against:

```yaml
['STANDARD', 'STRICT']
```

If validation fails:

- The rescue block captures the failure message.
- ServiceNow worknotes are updated.
- The play is terminated using `meta: end_play`.

### 6.2 SSH port discovery

The playbook checks whether TCP port 22 is accessible on the target server.

```yaml
ansible.builtin.wait_for:
  port: 22
  timeout: 5
  host: "{{ ip_addr }}"
```

The result is registered in:

`check_ssh_result`

If the SSH port is accessible, the target is treated as an SSH-managed server.

### 6.3 WinRM port discovery

If SSH is unavailable, the playbook checks TCP port 5985.

```yaml
ansible.builtin.wait_for:
  port: 5985
  host: "{{ ip_addr }}"
  timeout: 5
```

The result is registered in:

`check_winrm_result`

This helps identify a Windows server exposing WinRM over HTTP.

### 6.4 Handle unavailable ports

If both checks fail:

- ServiceNow is updated with a message that the required port is unavailable.
- The play is ended.

### 6.5 Dynamic inventory creation for Linux

If SSH port 22 is accessible:

```yaml
ansible.builtin.add_host:
  name: "{{ ip_addr }}"
  group: Dynamic_inventory
```

The server is added to the dynamic inventory group.

### 6.6 Dynamic inventory creation for Windows

If WinRM port 5985 is accessible:

```yaml
ansible.builtin.add_host:
  name: "{{ ip_addr }}"
  group: Dynamic_inventory
  ansible_port: 5985
  ansible_winrm_server_certs_validation: ignore
  ansible_winrm_transport: ntlm
  ansible_connection: winrm
  ansible_user: Administrator
  ansible_password: "{{ windows_admin_pass }}"
```

The Windows server is added with WinRM connection settings.

The administrator password is supplied from the encrypted vault.

## 7. Step 2 – Apply Hardening

**File:** `playbooks/02_apply_hardening.yml`

The second play executes against:

`Dynamic_inventory`

### 7.1 Connectivity verification

The playbook uses:

```yaml
ansible.builtin.wait_for_connection:
  delay: 2
  timeout: 60
```

If connectivity fails:

- ServiceNow is updated with the error message and target hostname.
- The play is terminated.

### 7.2 Gather system facts

The playbook gathers target system facts:

```yaml
ansible.builtin.setup:
```

The output is registered in:

`fact_result`

The gathered facts are used to identify the target operating system.

### 7.3 OS-specific role selection

The Linux role is invoked when:

```yaml
ansible_system == "Linux"
```

The Windows role is invoked when:

```yaml
ansible_os_family == "Windows"
```

This allows one orchestration playbook to execute the appropriate hardening implementation without requiring separate user executions for Linux and Windows.

---

# 8. Linux Server Hardening

**Role:** `Linux_server_hardening`

The Linux role evaluates existing password policy settings, calculates the initial compliance score, remediates non-compliant settings, and calculates the final compliance score.

## 8.1 Linux hardening workflow

```text
Linux Server Hardening Role
          |
          v
Read Existing Password Policies
          |
          v
Calculate Pre-Remediation Compliance
          |
          v
Is Compliance 100%?
          |
      +---+---+
      |       |
     Yes      No
      |       |
      v       v
 Report     Remediate
 Healthy    Password Policies
      |       |
      |       v
      |    Recheck Policies
      |       |
      +---+---+
          |
          v
 Calculate Post-Remediation Score
          |
          v
 Generate Compliance Report
          |
          v
 Update ServiceNow
```

## 8.2 Read existing password policies

**File:** `tasks/compliance_percentage.yml`

The playbook reads two Linux configuration files.

**File 1:**

```text
/etc/login.defs
```

Retrieved using:

```yaml
ansible.builtin.slurp:
  src: /etc/login.defs
```

Registered in:

`Password_login_details`

The following settings are extracted:

- `PASS_MIN_LEN`
- `PASS_MAX_DAYS`

**File 2:**

```text
/etc/security/pwquality.conf
```

Retrieved using:

```yaml
ansible.builtin.slurp:
  src: /etc/security/pwquality.conf
```

Registered in:

`Password_quality_details`

The following settings are extracted:

- `minclass`
- `maxrepeat`

The slurped content is Base64 decoded before processing.

## 8.3 Extract current policy values

The playbook extracts the configuration values and stores them in:

| Variable | Configuration |
|---|---|
| `found_minimum_pass_length` | `PASS_MIN_LEN` |
| `found_maximum_pass_expiry` | `PASS_MAX_DAYS` |
| `found_password_class` | `minclass` |
| `found_password_max_repeat` | `maxrepeat` |

These values represent the configuration found on the target server.

## 8.4 Calculate pre-remediation compliance

The playbook evaluates four conditions.

| Check | Compliance condition |
|---|---|
| Minimum password length | Existing value must be greater than or equal to required value |
| Maximum password expiry | Existing value must equal required value |
| Password character classes | Existing value must be greater than or equal to required value |
| Maximum repeated characters | Existing value must be greater than or equal to required value |

The results are stored in:

`compliance_results`

Example:

```yaml
compliance_results:
  - true
  - false
  - true
  - false
```

The compliance percentage is calculated using:

```text
(Number of passed checks / Total checks) × 100
```

With two successful checks out of four:

```text
(2 / 4) × 100 = 50%
```

The result is stored in:

`compilance_percentage`

## 8.5 Save pre-remediation compliance

The main role saves the initial compliance percentage:

`pre_remediation_score`

It also saves the initial compliance results:

`pre_compliance_results`

These values are retained for comparison with the post-remediation assessment.

## 8.6 Already-compliant server handling

If:

```yaml
pre_remediation_score | int == 100
```

the playbook:

- Updates ServiceNow with `VM is already Compliant`.
- Ends the play.

No password policy remediation is performed.

## 8.7 Linux password policy remediation

If the server is not fully compliant, the role updates the configuration files.

### Minimum password length

File:

```text
/etc/login.defs
```

Setting:

```text
PASS_MIN_LEN
```

Module:

`ansible.builtin.lineinfile`

The value is updated using `minimum_pass_length`.

### Maximum password expiry

File:

```text
/etc/login.defs
```

Setting:

```text
PASS_MAX_DAYS
```

The value is updated using `maximum_pass_expiry`.

### Minimum password character classes

File:

```text
/etc/security/pwquality.conf
```

Setting:

```text
minclass
```

The value is updated using `password_class`.

### Maximum repeated characters

File:

```text
/etc/security/pwquality.conf
```

Setting:

```text
maxrepeat
```

The value is updated using `password_max_repeat`.

Each remediation task is conditional on its corresponding compliance check failing.

Privilege escalation is enabled for the remediation block.

## 8.8 Post-remediation compliance assessment

After the policy updates, the playbook includes:

`compliance_percentage.yml`

again.

It reads the updated configuration values and recalculates compliance.

The results are saved in:

| Variable | Purpose |
|---|---|
| `post_remediation_score` | Final compliance percentage |
| `post_compliance_results` | Final individual compliance results |

This allows the automation to evaluate whether the remediation improved compliance.

## 8.9 Linux compliance report generation

The playbook creates a report filename:

```yaml
file_name: "/tmp/compliance_{{ inventory_hostname }}_{{ ansible_date_time.date }}.ext"
```

The template is selected using:

```yaml
src: "./../templates/compliance_report_{{ report_format | lower }}.j2"
```

Expected template names:

```text
compliance_report_json.j2
compliance_report_csv.j2
```

The generated report is stored on the Ansible control node because the template task uses:

```yaml
delegate_to: localhost
```

The report is intended to contain the pre-remediation and post-remediation compliance information.

## 8.10 Linux ServiceNow notification

After report generation, ServiceNow is updated with the report path:

```text
Successfully remediation done and file is created at <file_name>
```

The notification confirms that the report creation task completed successfully.

---

# 9. Windows Server Hardening

**Role:** `Windows_server_hardening`

The Windows role applies security configurations according to the selected baseline and calculates compliance based on four hardening operations.

## 9.1 Windows hardening workflow

```text
Windows Server Hardening
          |
          v
Select Security Baseline
          |
          v
Configure Password Policies
          |
          v
Configure Local Group Membership
          |
          v
Configure RDP Firewall Rule
          |
          v
Disable CredSSP
          |
          v
Calculate Compliance Percentage
          |
          v
Generate Compliance Report
          |
          v
Update ServiceNow
```

## 9.2 Select the security baseline

**File:** `Windows_server_hardening/tasks/main.yml`

The role supports two configurations.

### STANDARD baseline

| Setting | Value |
|---|---:|
| Password history | 8 |
| Minimum password length | 8 |
| Maximum password age | 180 days |
| Minimum password age | 0 days |
| RDP remote IP scope | any |
| RDP firewall profile | public |

### STRICT baseline

| Setting | Value |
|---|---:|
| Password history | 24 |
| Minimum password length | 14 |
| Maximum password age | 90 days |
| Minimum password age | 1 day |
| RDP remote IP scope | ***.***.1.0/24 |
| RDP firewall profile | private |

The selected values are stored using `ansible.builtin.set_fact`.

## 9.3 Configure Windows password policies

The role uses:

```yaml
community.windows.win_security_policy:
  section: System Access
  key: "{{ item.key }}"
  value: "{{ item.value }}"
```

The task loops through the following security settings:

| Policy | Description |
|---|---|
| `PasswordHistorySize` | Number of previous passwords remembered |
| `MinimumPasswordLength` | Minimum required password length |
| `MaximumPasswordAge` | Maximum password age |
| `MinimumPasswordAge` | Minimum password age |
| `PasswordComplexity` | Enables password complexity |

If the entire block succeeds:

```yaml
password_complexity: true
```

If it fails:

```yaml
password_complexity: false
```

The rescue block also displays the failure reason.

## 9.4 Identify the local Administrators group

The playbook resolves the built-in Administrators group using its SID:

```powershell
$SID = New-Object System.Security.Principal.SecurityIdentifier('S-1-5-32-544')
$group = $SID.Translate([System.Security.Principal.NTAccount])
Split-Path $group.Value -Leaf
```

The result is registered in:

`admin_group_name`

This approach helps identify the localized name of the built-in Administrators group instead of assuming its display name is always English.

## 9.5 Configure local group membership

The role manages the following Windows groups.

| Windows group | Member | Purpose |
|---|---|---|
| Administrators | SecurityAdmins | Adds the security administration group |
| Event Log Readers | Auditors | Grants event log reading access |
| Remote Desktop Users | RemoteUsers | Grants Remote Desktop group membership |
| Backup Operators | BackupOperators | Configured for STANDARD baseline |

The role uses:

`ansible.windows.win_group_membership`

The `pure: false` setting preserves existing members while ensuring the specified members are present.

For the STRICT baseline, the Backup Operators task supplies an empty member list.

If the group membership block succeeds:

`group_membership: true`

Otherwise:

`group_membership: false`

## 9.6 Configure RDP firewall access

The role creates an inbound firewall rule:

```text
Secure-RDP-IN-TCP
```

The rule allows TCP traffic on port:

```text
3389
```

Configuration:

| Parameter | Purpose |
|---|---|
| Direction | Inbound |
| Action | Allow |
| Protocol | TCP |
| Local port | 3389 |
| Display name | Secure RDP (Admin) |
| Remote IP | Baseline-dependent |
| Firewall profile | Baseline-dependent |

For STANDARD:

- RDP is configured with remote IP scope `any`.
- The public firewall profile is selected.

For STRICT:

- RDP is restricted to `***.***.1.0/24`.
- The private firewall profile is selected.

If the configuration block succeeds:

`rdp_enabled: true`

Otherwise:

`rdp_enabled: false`

## 9.7 Disable CredSSP

The role executes:

```powershell
Disable-WSManCredSSP -Role Server
```

This disables the CredSSP server role configuration.

If successful:

`disabled_credssp: true`

If unsuccessful:

`disabled_credssp: false`

The failure is captured through the rescue block.

## 9.8 Calculate Windows compliance percentage

The role builds a compliance list:

```yaml
compliance_report:
  - "{{ password_complexity | default(false) }}"
  - "{{ group_membership | default(false) }}"
  - "{{ rdp_enabled | default(false) }}"
  - "{{ disabled_credssp | default(false) }}"
```

The four checks are:

1. Password policy configuration.
2. Local group membership configuration.
3. RDP firewall configuration.
4. CredSSP disablement.

The percentage is calculated using:

```text
(Number of successful checks / 4) × 100
```

Example:

| Check | Result |
|---|---|
| Password policies | Passed |
| Group membership | Passed |
| RDP firewall | Failed |
| CredSSP disablement | Passed |

Result:

```text
(3 / 4) × 100 = 75%
```

The final result is stored in:

`compliance_percentage`

## 9.9 Windows compliance report generation

The report filename is created using:

```yaml
file_name: "/tmp/compliance_{{ inventory_hostname }}_{{ ansible_date_time.date }}.ext"
```

The template is selected based on:

```yaml
report_format | lower
```

The report is generated on the Ansible control node through `delegate_to: localhost`.

## 9.10 Windows ServiceNow notification

After report generation, the role includes the common ServiceNow task.

The worknotes contain:

- Confirmation of successful report generation.
- The generated report path.

---

# 10. Compliance Reporting

Both roles generate compliance reports on the Ansible control node.

### Supported formats

| Format | Expected template |
|---|---|
| JSON | `compliance_report_json.j2` |
| CSV | `compliance_report_csv.j2` |

### Linux report information

The Linux role retains:

- Pre-remediation compliance percentage.
- Pre-remediation compliance results.
- Post-remediation compliance percentage.
- Post-remediation compliance results.

### Windows report information

The Windows role retains:

- Selected security baseline.
- Password policy configuration result.
- Group membership configuration result.
- RDP firewall configuration result.
- CredSSP disablement result.
- Final compliance percentage.

The exact rendered report structure depends on the Jinja2 templates.

## 11. ServiceNow Integration

The project uses the shared ServiceNow task:

```text
common/snow.yml
```

ServiceNow worknotes are updated at different stages.

| Scenario | Notification |
|---|---|
| Input validation failure | Validation error |
| Both discovery ports unavailable | Required port unavailable |
| Discovery failure | Captured discovery error |
| Target connection failure | Connection error and hostname |
| Linux already compliant | VM is already compliant |
| Linux report generated | Report generation confirmation and file path |
| Windows report generated | Report generation confirmation and file path |

The project uses ServiceNow for execution visibility and operational reporting.

## 12. Technical Components

| Component | Purpose |
|---|---|
| `ansible.builtin.assert` | Validates input values |
| `ansible.builtin.wait_for` | Checks SSH and WinRM port availability |
| `ansible.builtin.add_host` | Creates dynamic inventory |
| `ansible.builtin.wait_for_connection` | Checks target connectivity |
| `ansible.builtin.setup` | Gathers operating system facts |
| `ansible.builtin.include_role` | Executes OS-specific hardening roles |
| `ansible.builtin.slurp` | Reads Linux configuration files |
| `ansible.builtin.set_fact` | Stores compliance and remediation results |
| `ansible.builtin.lineinfile` | Updates Linux password policy configuration |
| `community.windows.win_security_policy` | Configures Windows security policies |
| `ansible.windows.win_shell` | Executes Windows PowerShell commands |
| `ansible.windows.win_group_membership` | Manages Windows local group memberships |
| `community.windows.win_firewall_rule` | Manages the RDP firewall rule |
| `ansible.builtin.template` | Generates compliance reports |
| `ansible.builtin.include_tasks` | Includes common ServiceNow tasks |
| `ansible.builtin.meta` | Ends play execution |
| `block / rescue / always` | Implements error handling and cleanup |
| Jinja2 | Processes compliance data and renders reports |
| ServiceNow REST API | Updates worknotes |

## 13. Dependencies and Requirements

### Ansible collections

The supplied playbooks require:

- `ansible.utils`
- `community.windows`
- `ansible.windows`

### Linux target requirements

- SSH access.
- Privilege escalation permissions.
- `/etc/login.defs`.
- `/etc/security/pwquality.conf`.
- Required password policy configuration tools and PAM integration.

### Windows target requirements

- WinRM connectivity.
- Administrator permissions.
- PowerShell availability.
- Access to local security policy configuration.
- Access to Windows firewall configuration.
- Required Windows security and group management modules.

### Control node requirements

- Ansible installed.
- Required collections installed.
- Encrypted vault available.
- Access to common ServiceNow tasks.
- Jinja2 compliance report templates available.

## 14. Important Implementation Observations

### 14.1 Critical: Windows RDP firewall rule is removed unconditionally

The Windows role contains:

```yaml
always:
  - ansible.windows.win_shell:
      Remove-NetFirewallRule -DisplayName "Secure-RDP-IN-TCP"
```

This task runs regardless of whether the RDP firewall configuration succeeded or failed.

Consequently, the role creates the firewall rule and then attempts to remove it immediately.

This means the configured RDP rule will not remain in place after the block completes.

**Recommendation:** Remove this task from the `always` section if the intention is to retain the RDP hardening rule.

### 14.2 Linux maximum repeated character comparison

The current Linux compliance condition is:

```yaml
found_password_max_repeat | int >= password_max_repeat
```

For a maximum-repeat policy, a lower value is generally more restrictive.

For example:

| Existing value | Required maximum | Compliance |
|---:|---:|---|
| 2 | 3 | Compliant |
| 3 | 3 | Compliant |
| 4 | 3 | Non-compliant |

The comparison should therefore generally be:

```yaml
found_password_max_repeat | int <= password_max_repeat
```

### 14.3 Linux password policy file parsing

The extraction logic assumes that the required settings exist in the configuration files.

For example:

```yaml
select('match', '^PASS_MIN_LEN') | list | first
```

If the setting is missing or commented out, the expression may fail or retrieve an unintended value.

Consider handling missing and commented configuration lines explicitly.

Also consider that the `minclass` and `maxrepeat` settings can be commented or absent in `pwquality.conf`.

### 14.4 Linux password policy remediation should be validated

The playbook updates configuration files, but does not explicitly validate that the active PAM password policy consumes the expected settings.

A configuration file update alone does not prove that the complete password enforcement mechanism is functioning.

### 14.5 Compliance percentage measures task success on Windows

The Windows compliance calculation uses the success or failure of each configuration block.

It does not independently read back every Windows policy after remediation to confirm its effective value.

For stronger compliance assurance, perform a separate verification of the resulting Windows security settings.

### 14.6 RDP baseline and firewall profiles

The STRICT baseline restricts the remote IP scope to:

```text
***.***.1.0/24
```

This is a fixed network range.

Verify that this is the intended administrative network before applying the strict baseline to other environments.

Also verify that selecting the public or private firewall profile matches the target server's actual network profile.

### 14.7 Linux compliance report file extension

The Linux role currently uses:

```yaml
file_name: "/tmp/compliance_{{ inventory_hostname }}_{{ ansible_date_time.date }}.ext"
```

The extension is always `.ext`, even though JSON and CSV formats are supported.

Consider deriving the extension from `report_format`:

- JSON → `.json`
- CSV → `.csv`

The Windows role has the same filename convention and should be updated as well.

### 14.8 Windows group membership and baseline behavior

For STRICT baseline, the Backup Operators task supplies an empty member list.

Because `pure: false` is used, this does not mean all existing Backup Operators membership is removed.

It simply does not add the `BackupOperators` account through this task.

### 14.9 Report generation and ServiceNow reporting

The ServiceNow message confirms that the report was generated and gives its path.

The supplied implementation does not show an upload of the generated report to ServiceNow or another document repository.

The file remains on the Ansible control node unless an additional transfer or upload task is implemented.

### 14.10 Operating system discovery is based on port availability

The discovery playbook uses ports 22 and 5985 to determine the connection method.

Port availability is not definitive proof of operating system identity.

For example, a Linux system may expose port 5985, or a Windows server may have SSH enabled.

The second play gathers facts and selects the hardening role based on actual operating system facts, which is an important additional safeguard.

### 14.11 Both ports available

If both SSH and WinRM are accessible, both `add_host` tasks can add the same IP to the same inventory group.

The Windows task may overwrite connection variables for that host.

Consider explicitly handling the scenario where both ports are accessible, rather than relying only on the current port checks.

### 14.12 Error handling in the hardening roles

The Windows role has individual rescue blocks for password policies, group membership, RDP, and CredSSP.

This helps preserve the execution flow and allows the compliance calculation to capture individual failures.

The Linux role has a broader outer rescue block that displays errors but does not explicitly report every remediation failure to ServiceNow.

Consider adding structured failure reporting for both operating systems.

## 15. Final Outcome

This use case implements a centralized Linux and Windows server hardening framework.

The automation performs:

1. Input validation.
2. Security baseline selection.
3. Report format validation.
4. SSH and WinRM port discovery.
5. Dynamic inventory creation.
6. Target connectivity validation.
7. Operating system identification.
8. OS-specific role execution.
9. Linux password policy assessment and remediation.
10. Windows password and group policy hardening.
11. Windows RDP firewall configuration.
12. CredSSP disablement.
13. Compliance percentage calculation.
14. Compliance report generation.
15. ServiceNow worknotes updates.

**Current implementation status:** The project has a modular orchestration design with separate Linux and Windows hardening roles. The most important correction is the unconditional removal of the Windows RDP firewall rule. The Linux repeated-character compliance comparison, configuration parsing, report extensions, and post-remediation verification should also be improved before production deployment.