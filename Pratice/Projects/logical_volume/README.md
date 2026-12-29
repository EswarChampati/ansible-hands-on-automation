# Linux Logical Volume Monitoring and Automated Remediation

## 1. Overview

This Ansible use case monitors filesystem utilization on a target Linux server and automatically extends Logical Volumes when disk utilization exceeds the configured threshold.

The workflow uses Ansible system facts to identify filesystems with less than 10% available space.

For each critical filesystem, the automation:

- Identifies its associated Volume Group (VG) and Logical Volume (LV).
- Checks the available free capacity in the Volume Group.
- Compares the available VG capacity against the requested expansion size.
- Reports a capacity alert if sufficient free space is unavailable.
- Extends the Logical Volume by the requested size.
- Resizes the filesystem using the LVM module.
- Gathers fresh system facts.
- Verifies the updated filesystem utilization and remaining VG capacity.
- Reports the remediation results through ServiceNow.

The workflow supports dynamic remediation of multiple detected critical filesystems.

## 2. Project Structure

```text
Practice/
└── Projects/
    └── logical_volume/
        ├── calling.yml
        └── logical_volume_role/
            └── tasks/
                ├── main.yml
                ├── check_connectivity.yml
                ├── analyze_disks.yml
                ├── process_remediation.yml
                └── remediate_dynamic.yml
```

### File Responsibilities

| File | Responsibility |
|---|---|
| `calling.yml` | Validates inputs, creates dynamic inventory, and invokes the role |
| `tasks/main.yml` | Orchestrates connectivity, disk analysis, and remediation |
| `tasks/check_connectivity.yml` | Validates target server connectivity |
| `tasks/analyze_disks.yml` | Gathers mount information and identifies critical filesystems |
| `tasks/process_remediation.yml` | Reports critical disks and triggers remediation for each |
| `tasks/remediate_dynamic.yml` | Identifies VG/LV, checks available capacity, extends the LV, and verifies the result |

## 3. Mandatory Inputs

The following variables are expected to be supplied through the Ansible execution environment, such as AWX surveys or extra variables.

| Variable | Description | Example |
|---|---|---|
| `ip_addr` | IPv4 address of the target Linux server | `***.***.1.10` |
| `add_size` | Additional capacity to allocate to the Logical Volume | `5G` |

### Important

The requested expansion size is applied to each eligible logical volume processed by the remediation loop.

For example, if three critical filesystems are identified and each has sufficient VG capacity, the workflow attempts to extend each associated LV by `5G`.

## 4. Internal Variables

| Variable | Defined in | Description |
|---|---|---|
| `full_disk` | `analyze_disks.yml` | List of filesystems with less than 10% available space |
| `item` | `analyze_disks.yml` | Loop variable representing an individual mount entry |
| `current_disk_item` | `process_remediation.yml` | Current critical filesystem being remediated |
| `dynamic_vg` | `remediate_dynamic.yml` | Extracted Volume Group name |
| `dynamic_lv` | `remediate_dynamic.yml` | Extracted Logical Volume name |
| `vg_avail_size_before` | `remediate_dynamic.yml` | Available VG capacity before expansion |
| `vg_avail_size_after` | `remediate_dynamic.yml` | Available VG capacity after expansion |
| `new_disk_stats` | `remediate_dynamic.yml` | Updated filesystem statistics after remediation |
| `snow_notes` | ServiceNow include tasks | Worknotes content passed to the common ServiceNow task |
| `status_code` | ServiceNow include tasks | Status value supplied to the ServiceNow task |
| `iautomate_success` | ServiceNow include tasks | Additional status/message variable supplied to the common task |

## 5. Execution Flow

### Step 1: Input validation

**File:** `calling.yml`

The first play executes on localhost.

It performs the following validations:

1. Checks whether `ip_addr` matches the IPv4 regular expression.
2. Checks whether `add_size` is defined.
3. Checks whether `add_size` is non-empty.

If validation succeeds, the workflow proceeds to dynamic inventory creation.

### Step 2: Dynamic inventory creation

**File:** `calling.yml`

The target Linux server is added dynamically:

```yaml
ansible.builtin.add_host:
  ansible_user: ansible
  name: "{{ ip_addr }}"
  group: linux
```

| Parameter | Value |
|---|---|
| Host name | Supplied IP address |
| Inventory group | `linux` |
| SSH user | `ansible` |

The second play executes against the dynamically created Linux host.

### Step 3: Role invocation

**File:** `calling.yml`

The second play loads the common and encrypted variable files and invokes:

```yaml
roles:
  - logical_volume_role
```

The role is responsible for the entire monitoring and remediation process.

### Step 4: Connectivity verification

**File:** `tasks/main.yml` and `tasks/check_connectivity.yml`

The role first includes the connectivity task file.

The target server connection is checked using:

```yaml
ansible.builtin.wait_for_connection:
  delay: 3
  timeout: 30
```

If connectivity fails:

- The rescue block captures the failure message.
- ServiceNow worknotes are updated using the common task.
- A failure status and connection message are supplied.
- The play is ended using `meta: end_play`.

### Step 5: Gather system facts

**File:** `tasks/analyze_disks.yml`

After connectivity succeeds, the playbook gathers system facts:

```yaml
ansible.builtin.setup:
```

Privilege escalation is enabled.

This gathers information about the target Linux system, including:

- Filesystem mount points.
- Total filesystem capacity.
- Available filesystem capacity.
- Filesystem devices.
- LVM-related facts.

The `ansible_mounts` fact is used to identify filesystems with critical disk utilization.

### Step 6: Initialize the critical disk list

**File:** `tasks/analyze_disks.yml`

The playbook initializes an empty list:

```yaml
- name: Initialize the Empty list
  ansible.builtin.set_fact:
    full_disk: []
```

This list stores the filesystems that meet the critical disk utilization condition.

### Step 7: Identify critical filesystems

**File:** `tasks/analyze_disks.yml`

The playbook loops through:

```yaml
ansible_mounts
```

The following conditions are evaluated:

```yaml
when:
  - item.size_total > 0
  - item.size_available < (item.size_total * 0.1)
```

A filesystem is classified as critical when:

1. Its total size is greater than zero.
2. Its available space is less than 10% of its total capacity.

The matching filesystem entries are appended to `full_disk`.

**Example:**

| Metric | Value |
|---|---:|
| Total filesystem capacity | 100 GB |
| Available capacity | 5 GB |
| Used capacity | 95 GB |
| Available percentage | 5% |
| Utilization | 95% |

Since available capacity is less than 10%, the filesystem is added to `full_disk`.

### Step 8: Healthy system handling

**File:** `tasks/analyze_disks.yml`

If no critical filesystems are identified:

```yaml
when: full_disk | length == 0
```

The playbook:

- Displays `System Healthy. No disks > 90% full.`
- Updates ServiceNow with the healthy status.
- Ends the play using `meta: end_play`.

No remediation is performed in this scenario.

### Step 9: Critical disk reporting

**File:** `tasks/main.yml` and `tasks/process_remediation.yml`

If the critical disk list is not empty, the role includes `process_remediation.yml`.

The playbook first updates ServiceNow with a critical storage alert.

For every filesystem in `full_disk`, the notification includes:

- Filesystem device.
- Mount point.
- Current utilization percentage.
- An indication that automatic remediation is being initiated.

The utilization percentage is calculated using:

```yaml
((disk.block_used / disk.block_total) * 100) | int
```

### Step 10: Dynamic VG and LV identification

**File:** `tasks/remediate_dynamic.yml`

The remediation task executes once for each filesystem in `full_disk`.

The first operation extracts the VG and LV names from the filesystem device path.

Example device:

```text
/dev/mapper/vg_data-lv_logs
```

The playbook uses:

```yaml
dynamic_vg: "{{ (current_disk_item.device | basename).split('-')[0] }}"
dynamic_lv: "{{ (current_disk_item.device | basename).split('-')[1] }}"
```

Expected extracted values:

| Variable | Value |
|---|---|
| `dynamic_vg` | `vg_data` |
| `dynamic_lv` | `lv_logs` |

These values are subsequently used by the LVM module.

### Step 11: Check available Volume Group capacity

**File:** `tasks/remediate_dynamic.yml`

The available VG capacity is retrieved from:

```yaml
ansible_lvm.vgs[dynamic_vg].free_g
```

The value is stored in:

`vg_avail_size_before`

This represents the available free capacity in the corresponding Volume Group before expansion.

The playbook then compares the available capacity with the requested `add_size`.

### Step 12: Insufficient VG capacity handling

**File:** `tasks/remediate_dynamic.yml`

The capacity condition is:

```yaml
when: (vg_avail_size_before | float) <
      (add_size | replace('G', '') | replace('g', '') | float)
```

If the available VG capacity is less than the requested expansion size:

1. ServiceNow is updated with a capacity alert.
2. The requested expansion size is reported.
3. The available VG capacity is reported.
4. The play is ended using `meta: end_play`.

This prevents the subsequent LV expansion task from running when the available capacity is insufficient.

### Step 13: Report pre-remediation statistics

**File:** `tasks/remediate_dynamic.yml`

When sufficient VG capacity is available, the playbook updates ServiceNow with the pre-remediation details.

The notification includes:

- Logical Volume name.
- Volume Group name.
- Available VG capacity before expansion.
- Current filesystem utilization percentage.

This provides a record of the storage condition before remediation.

### Step 14: Extend the Logical Volume and filesystem

**File:** `tasks/remediate_dynamic.yml`

The actual expansion is performed using:

```yaml
community.general.lvol:
  vg: "{{ dynamic_vg }}"
  lv: "{{ dynamic_lv }}"
  size: "+{{ add_size }}"
  resizefs: true
```

Privilege escalation is enabled.

The module performs two important operations:

1. Extends the requested Logical Volume by the additional capacity.
2. Resizes the filesystem to use the expanded logical volume.

For example:

If the requested expansion size is `5G`, the task attempts to extend the LV by an additional 5 GB.

The `resizefs: true` parameter instructs the module to resize the filesystem after extending the LV.

### Step 15: Gather updated system facts

**File:** `tasks/remediate_dynamic.yml`

After the LV extension, the playbook gathers facts again:

```yaml
ansible.builtin.setup:
```

This refreshes the system information so the updated filesystem and LVM capacities can be evaluated.

### Step 16: Retrieve remaining VG capacity

The playbook extracts the updated free VG capacity:

```yaml
vg_avail_size_after: "{{ ansible_lvm.vgs[dynamic_vg].free_g }}"
```

The value is stored in:

`vg_avail_size_after`

This represents the remaining free space in the Volume Group after expansion.

### Step 17: Retrieve updated filesystem statistics

The playbook selects the updated mount entry corresponding to the original critical mount point.

```yaml
new_disk_stats: "{{ ansible_mounts
  | selectattr('mount', 'equalto', current_disk_item.mount)
  | first }}"
```

This retrieves the updated filesystem information for the same mount point.

The refreshed statistics are used to calculate the new filesystem utilization percentage.

### Step 18: Report remediation success

**File:** `tasks/remediate_dynamic.yml`

After successful LV extension and refreshed fact gathering, ServiceNow is updated with the remediation result.

The notification contains:

- Logical Volume name.
- Volume Group name.
- Expansion size.
- Remaining VG capacity.
- Updated filesystem utilization percentage.

This provides visibility into the storage condition after remediation.

### Step 19: Remediation failure handling

**File:** `tasks/process_remediation.yml`

The remediation workflow is enclosed in a block with a rescue section.

If an operation fails:

- The rescue block captures `ansible_failed_result.msg`.
- A debug message displays the remediation failure.

The supplied rescue block does not explicitly send a failure notification to ServiceNow.

## 6. ServiceNow Integration

The role directly includes the common ServiceNow task:

```text
../../../../common/snow.yml
```

The ServiceNow task is delegated to localhost.

The following information is passed through variables:

| Variable | Purpose |
|---|---|
| `snow_notes` | Worknotes content |
| `status_code` | Status value passed to the common task |
| `iautomate_success` | Additional execution status or message |

### Notification scenarios

| Scenario | Reported information |
|---|---|
| Connection failure | Target connection failure |
| No critical filesystem | Healthy system status |
| Critical filesystem detected | Device, mount point, utilization |
| Insufficient VG capacity | Requested size and available VG capacity |
| Pre-remediation | Current utilization and available VG capacity |
| Successful remediation | Expansion size, remaining VG capacity, new utilization |
| Remediation failure | Debug message with the failure reason |

The exact interpretation of `status_code` and `iautomate_success` depends on the implementation of the common ServiceNow task and its referenced template.

## 7. Technical Components

| Component | Purpose |
|---|---|
| `ansible.builtin.assert` | Validates input variables |
| `ansible.builtin.add_host` | Creates dynamic inventory |
| `ansible.builtin.include_role` / role declaration | Invokes the LVM automation role |
| `ansible.builtin.wait_for_connection` | Checks target connectivity |
| `ansible.builtin.setup` | Gathers Linux and LVM facts |
| `ansible.builtin.set_fact` | Stores disk and LVM information |
| `ansible.builtin.debug` | Displays disk and remediation information |
| `ansible.builtin.include_tasks` | Includes modular task files |
| `ansible.builtin.meta` | Ends play execution |
| `community.general.lvol` | Extends the Logical Volume and resizes its filesystem |
| `ansible_mounts` | Provides filesystem mount information |
| `ansible_lvm.vgs` | Provides Volume Group capacity information |
| Jinja2 filters | Extracts VG/LV names and calculates utilization |
| Linux LVM | Logical volume management |
| ServiceNow REST API | Updates worknotes |

## 8. Storage Remediation Logic

### Critical filesystem identification

The current logic is based on available capacity:

```text
Available space < 10% of total filesystem capacity
```

This is equivalent to identifying filesystems with utilization greater than 90%, subject to the strict less-than comparison.

### VG capacity validation

Before expanding the LV:

```text
Available VG capacity >= Requested expansion size
```

If sufficient capacity is unavailable, the workflow reports the capacity issue and terminates execution.

### Logical Volume expansion

When sufficient capacity exists:

```text
New LV size = Existing LV size + Requested expansion size
```

The filesystem is resized using `resizefs: true`.

### Post-remediation verification

The playbook refreshes system facts and checks:

- Remaining VG capacity.
- Updated filesystem capacity.
- Updated filesystem utilization.

## 9. Dependencies and Requirements

### Ansible collection

The following collection is required:

- `community.general`

The `ansible.utils` collection is also required for the IPv4 validation expression.

### Target server requirements

- Linux operating system.
- SSH connectivity.
- LVM-based storage configuration.
- Existing Volume Groups and Logical Volumes.
- Supported filesystem for automatic resizing.
- Privilege escalation permissions.
- Sufficient free VG capacity for the requested expansion.
- Correct LVM facts available through Ansible setup.

## 10. Important Implementation Observations

### 10.1 Add-size validation is incomplete

The calling playbook checks whether `add_size` is defined and non-empty.

However, it does not verify that the supplied value is a valid numeric capacity with an accepted unit.

Consider validating values such as `5G`, `1024M`, or other supported LVM size formats before starting remediation.

### 10.2 Dynamic VG/LV extraction assumes a simple device naming format

The current implementation uses:

```yaml
.split('-')[0]
.split('-')[1]
```

This can produce incorrect results when VG or LV names contain hyphens.

LVM device mapper paths escape hyphens inside VG and LV names. A simple split on `-` does not correctly decode every such path.

A more robust device-mapping approach should be considered before using this against environments with hyphenated VG or LV names.

### 10.3 Only mapper devices are remediated

The final condition is:

```yaml
when: "'mapper' in current_disk_item.device"
```

Therefore, even if a filesystem is identified as critical, its remediation task only proceeds when the device path contains `mapper`.

Non-LVM filesystems are not expanded by this task.

### 10.4 Capacity comparison uses GB values

The playbook retrieves:

```yaml
ansible_lvm.vgs[dynamic_vg].free_g
```

and compares it against a value created by removing `G` or `g` from `add_size`.

This assumes the capacity values are represented consistently in GB.

Be careful with alternative input units such as MB or TB. The current expression does not convert these units into a common numeric unit.

### 10.5 Insufficient capacity ends the entire play

The capacity check uses:

```yaml
ansible.builtin.meta: end_play
```

This terminates the current play, not just the current filesystem's remediation.

If multiple critical disks are identified, an insufficient capacity condition for one disk can stop processing subsequent disks.

### 10.6 Healthy status ends the play

When `full_disk` is empty, `meta: end_play` correctly prevents unnecessary remediation.

### 10.7 Remediation failure notification is incomplete

The rescue section in `process_remediation.yml` only displays a debug message.

Consider sending the failure reason to ServiceNow so that failed expansion operations are visible in the incident worknotes.

### 10.8 Mount statistics must be available after resizing

The workflow selects the refreshed mount entry using the original mount point.

If no matching mount entry is returned, the `first` filter may not provide usable statistics. Consider checking that the updated mount entry exists before calculating utilization.

### 10.9 Connectivity task YAML indentation

Verify the indentation of `delay` and `timeout` in `check_connectivity.yml`.

They must be parameters nested under `ansible.builtin.wait_for_connection`, not sibling keys of the module.

### 10.10 Task file include paths

In `tasks/main.yml`, the includes are written as:

```yaml
file: tasks/check_connectivity.yml
file: tasks/analyze_disks.yml
file: tasks/process_remediation.yml
```

Because these files are already under the role's `tasks` directory, verify that the paths resolve correctly. The conventional role-relative references would normally be:

```yaml
file: check_connectivity.yml
file: analyze_disks.yml
file: process_remediation.yml
```

### 10.11 VG capacity is checked independently for each critical disk

Each remediation iteration checks the current VG free capacity before expanding its corresponding LV.

This is important when multiple LVs share the same VG: expansion of an earlier LV reduces the free capacity available to later iterations.

## 11. Final Outcome

This use case implements an automated Linux storage monitoring and LVM expansion workflow.

The automation performs:

1. Input validation.
2. Dynamic inventory creation.
3. Connectivity verification.
4. Linux system fact gathering.
5. Filesystem utilization analysis.
6. Critical filesystem identification.
7. ServiceNow capacity alert reporting.
8. Dynamic VG and LV identification.
9. Available VG capacity validation.
10. Logical Volume expansion.
11. Automatic filesystem resizing.
12. Updated storage fact gathering.
13. Post-remediation capacity verification.
14. ServiceNow remediation reporting.

**Current implementation status:** The core monitoring, VG capacity validation, LVM expansion, filesystem resize, and post-remediation reporting logic is implemented. Dynamic VG/LV name extraction, unit conversion, task-file paths, and the play-wide termination behavior should be reviewed before production deployment.