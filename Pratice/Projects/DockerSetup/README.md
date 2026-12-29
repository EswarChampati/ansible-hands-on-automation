# Docker Setup and PostgreSQL Container Deployment

## 1. Overview

This Ansible use case automates the installation and configuration of Docker on a target Ubuntu Linux server and deploys a PostgreSQL database inside a Docker container.

The workflow also demonstrates Docker volume-based persistent storage by:

- Installing Docker and its required dependencies.
- Configuring the official Docker APT repository.
- Adding the Ansible connection user to the Docker group.
- Pulling the PostgreSQL Docker image.
- Creating a persistent Docker volume.
- Deploying a PostgreSQL container with the volume attached.
- Creating an `employees` table.
- Inserting sample employee records.
- Stopping and restarting the container.
- Verifying that database records remain available after the container restart.
- Reporting the execution result through ServiceNow worknotes.

The use case is specifically designed for Ubuntu servers.

## 2. Project Structure

```text
Practice/
└── Projects/
    └── DockerSetup/
        ├── calling.yml
        └── Docker_postgres/
            ├── defaults/
            ├── files/
            ├── handlers/
            ├── meta/
            ├── tasks/
            │   ├── main.yml
            │   ├── docker-setup.yml
            │   └── postgres.yml
            ├── templates/
            ├── tests/
            ├── vars/
            └── README.md
```

### File Responsibilities

| File | Responsibility |
|---|---|
| `calling.yml` | Validates the target IP, creates dynamic inventory, and invokes the role |
| `tasks/main.yml` | Controls connectivity checks, OS validation, Docker installation, and PostgreSQL deployment |
| `tasks/docker-setup.yml` | Installs Docker and configures the Docker APT repository |
| `tasks/postgres.yml` | Deploys PostgreSQL, creates the database table, inserts sample data, and tests persistence |

## 3. Mandatory Inputs and Configuration Variables

### Mandatory input

| Variable | Description | Example |
|---|---|---|
| `ip_addr` | IPv4 address of the target Ubuntu server | `***.***.1.10` |

The target connection username is configured as `ansible` in the dynamic inventory.

### Configuration variables

The role references the following variables. Their actual default values should be verified in the role's `defaults/main.yml` and `vars/main.yml`.

| Variable | Purpose |
|---|---|
| `dependecies` | APT dependencies required before adding the Docker repository |
| `docker_requirements` | Docker Engine and associated packages to install |
| `image_name` | PostgreSQL Docker image name and tag |
| `volume_name` | Docker volume used for persistent database storage |
| `container_name` | PostgreSQL container name |
| `db_user` | PostgreSQL database username |
| `db_pass` | PostgreSQL database password |
| `db_name` | PostgreSQL database name |
| `arch_mapping` | Maps the target CPU architecture to Docker repository architecture |

### Architecture mapping

Defined in `calling.yml`:

```yaml
arch_mapping:
  x86_64: amd64
  aarch64: arm64
```

This mapping is used to construct the Docker APT repository configuration for the target machine.

## 4. Execution Flow

### Step 1: Target IP validation

**File:** `calling.yml`

The first play runs on localhost.

It validates the supplied IPv4 address using an Ansible assertion and a regular expression.

The validation checks that the IP address follows the IPv4 format.

If validation fails:

- The rescue block captures the failure reason.
- ServiceNow worknotes are updated with the validation error.
- The play is terminated using `meta: end_play`.

### Step 2: Dynamic inventory creation

**File:** `calling.yml`

After successful validation, the target Linux server is added dynamically.

```yaml
ansible.builtin.add_host:
  ansible_user: ansible
  name: "{{ ip_addr }}"
  group: dynamic_VM
```

The dynamic inventory configuration is:

| Parameter | Value |
|---|---|
| Host name | Supplied IP address |
| Inventory group | `dynamic_VM` |
| SSH user | `ansible` |

The second play executes against the `dynamic_VM` group.

### Step 3: Role invocation

**File:** `calling.yml`

The Docker and PostgreSQL automation is executed using:

```yaml
ansible.builtin.include_role:
  name: Docker_postgres
```

The role handles the complete installation and database deployment workflow.

### Step 4: Target connectivity validation

**File:** `Docker_postgres/tasks/main.yml`

The role checks connectivity using `ansible.builtin.wait_for_connection`.

| Parameter | Value |
|---|---|
| Delay | 2 seconds |
| Timeout | 60 seconds |

If the connection fails:

1. The rescue block captures the failure reason.
2. ServiceNow worknotes are updated.
3. The play is terminated using `meta: end_play`.

### Step 5: Gather target system information

**File:** `Docker_postgres/tasks/main.yml`

The playbook explicitly gathers system facts using:

```yaml
ansible.builtin.setup:
```

The gathered facts are used to identify the target operating system and its architecture.

### Step 6: Operating system validation

**File:** `Docker_postgres/tasks/main.yml`

The playbook checks:

```yaml
when: ansible_distribution != 'Ubuntu'
```

If the target operating system is not Ubuntu:

- ServiceNow worknotes are updated with an incompatibility message.
- The play is terminated.

This restriction exists because the Docker installation tasks use Ubuntu-specific APT repository configuration and package management.

### Step 7: Docker installation

**File:** `Docker_postgres/tasks/docker-setup.yml`

The Docker setup workflow is included using `include_tasks`.

#### 7.1 Install dependencies

The playbook installs the packages listed in `dependecies` using the APT module.

```yaml
ansible.builtin.apt:
  update_cache: yes
  name: "{{ dependecies }}"
  state: present
```

Privilege escalation is enabled.

#### 7.2 Create the APT keyring directory

The directory `/etc/apt/keyrings` is created with permission `0755`.

This directory stores the Docker repository signing key.

#### 7.3 Download and configure Docker's GPG key

The playbook downloads the Docker public GPG key and converts it into the dearmored keyring format.

```bash
curl -fsSL https://download.docker.com/linux/ubuntu/gpg |
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

The `creates` parameter prevents execution if the keyring file already exists.

#### 7.4 Identify the Ubuntu release

The Ubuntu release name is stored in:

```yaml
ubuntu_release_name: "{{ ansible_distribution_release }}"
```

This value is used while configuring the Docker APT repository.

#### 7.5 Add the Docker APT repository

The Docker repository is configured using:

- CPU architecture from `arch_mapping`.
- Ubuntu release name.
- Docker GPG keyring.
- Stable repository channel.

The repository configuration is stored in the Docker APT source file.

#### 7.6 Install Docker packages

The playbook installs the packages specified in `docker_requirements`.

The APT cache is updated after adding the Docker repository.

#### 7.7 Add the Ansible user to the Docker group

The current Ansible connection user is added to the Docker group.

```yaml
ansible.builtin.user:
  name: "{{ ansible_user }}"
  groups: docker
  append: yes
```

This is intended to allow the user to execute Docker commands without using sudo for every Docker operation.

#### 7.8 Reset the connection

The connection is reset using:

```yaml
ansible.builtin.meta: reset_connection
```

This allows the subsequent connection to pick up the updated group membership.

If Docker setup fails, its rescue block reports the failure reason to ServiceNow.

### Step 8: PostgreSQL deployment

**File:** `Docker_postgres/tasks/postgres.yml`

After Docker installation, the PostgreSQL deployment workflow begins.

#### 8.1 Install the Python PostgreSQL library

The playbook installs:

```text
python3-psycopg2
```

This library is used by Ansible's PostgreSQL modules to communicate with PostgreSQL.

#### 8.2 Pull the PostgreSQL image

The image is pulled using:

```yaml
community.docker.docker_image:
  name: "{{ image_name }}"
  source: pull
  state: present
```

The image name is supplied through `image_name`.

#### 8.3 Create the persistent Docker volume

A Docker volume is created using:

```yaml
community.docker.docker_volume:
  name: "{{ volume_name }}"
  state: present
```

The volume provides persistent storage independent of the container's writable filesystem.

#### 8.4 Start the PostgreSQL container

The PostgreSQL container is deployed using `community.docker.docker_container`.

Configuration:

| Parameter | Purpose |
|---|---|
| `container_name` | Name assigned to the PostgreSQL container |
| `image_name` | PostgreSQL image |
| `state` | `started` |
| Port mapping | `5432:5432` |
| Volume | Named Docker volume |
| `POSTGRES_USER` | Database username |
| `POSTGRES_PASSWORD` | Database password |
| `POSTGRES_DB` | Database name |

The container receives its database configuration through environment variables.

#### 8.5 Wait for PostgreSQL availability

The playbook waits for port `5432` to become available.

```yaml
ansible.builtin.wait_for:
  port: 5432
  delay: 5
```

This checks that the PostgreSQL port is accepting connections before database operations proceed.

### Step 9: Create the employees table

The playbook creates the `employees` table using `community.postgresql.postgresql_query`.

SQL query:

```sql
CREATE TABLE IF NOT EXISTS employees (
    id SERIAL PRIMARY KEY,
    name TEXT,
    role TEXT
);
```

The table contains:

| Column | Data type | Description |
|---|---|---|
| `id` | SERIAL | Auto-incrementing primary key |
| `name` | TEXT | Employee name |
| `role` | TEXT | Employee role |

The `IF NOT EXISTS` condition prevents an error when the table already exists.

### Step 10: Insert sample employee records

The playbook inserts two sample records:

```sql
INSERT INTO employees (name, role)
VALUES
    ('Eswar', 'SR2'),
    ('Someone', 'D');
```

The query is executed using the PostgreSQL query module.

### Step 11: Container restart and persistence validation

This is the important validation section of the use case.

The playbook performs the following operations:

1. Stops the PostgreSQL container.
2. Starts the same container again.
3. Executes a SELECT query against the employees table.
4. Registers the query output in `query_output`.
5. Displays the returned database records.

SQL query:

```sql
SELECT * FROM employees;
```

The purpose is to verify that previously inserted database records are still available after the container restart.

This demonstrates the use of persistent Docker volume storage.

### Step 12: Stop the PostgreSQL container

After the persistence verification, the playbook stops the PostgreSQL container.

The container is not removed, and the named Docker volume is not removed by the supplied tasks.

### Step 13: ServiceNow success notification

After successful PostgreSQL operations, the playbook updates ServiceNow worknotes:

`Done with the operation Docker and postgres with volumes`

### Step 14: Failure handling

The workflow contains nested block and rescue sections.

**Docker setup failure:**

- Reports the Docker setup failure reason to ServiceNow.

**PostgreSQL operation failure:**

- Reports the PostgreSQL failure reason.
- Ends the play using `meta: end_play`.

**Outer container workflow failure:**

- Reports a generic container-related error to ServiceNow.
- Ends the play.

## 5. ServiceNow Integration

The workflow directly includes the common ServiceNow task:

```yaml
../../common/snow.yml
```

The included task is delegated to localhost.

| Scenario | ServiceNow worknotes |
|---|---|
| Invalid IP address | Validation error |
| Target connection failure | Connection failure reason |
| Unsupported operating system | Ubuntu compatibility message |
| Docker installation failure | Docker setup failure reason |
| PostgreSQL operation failure | PostgreSQL failure reason |
| Container workflow failure | Generic container failure |
| Successful deployment and persistence test | Docker and PostgreSQL volume operation completed |

## 6. Technical Components

| Component | Purpose |
|---|---|
| `ansible.builtin.assert` | Validates the target IP |
| `ansible.builtin.add_host` | Creates dynamic inventory |
| `ansible.builtin.include_role` | Invokes Docker PostgreSQL role |
| `ansible.builtin.wait_for_connection` | Checks target connectivity |
| `ansible.builtin.setup` | Gathers operating system facts |
| `ansible.builtin.apt` | Installs Ubuntu packages |
| `ansible.builtin.file` | Creates the APT keyring directory |
| `ansible.builtin.shell` | Downloads and converts the Docker GPG key |
| `ansible.builtin.apt_repository` | Configures the Docker APT repository |
| `ansible.builtin.user` | Adds the Ansible user to the Docker group |
| `ansible.builtin.meta` | Resets connections and ends plays |
| `community.docker.docker_image` | Pulls the PostgreSQL image |
| `community.docker.docker_volume` | Creates a persistent Docker volume |
| `community.docker.docker_container` | Creates and manages the PostgreSQL container |
| `community.postgresql.postgresql_query` | Executes PostgreSQL SQL queries |
| `ansible.builtin.wait_for` | Waits for PostgreSQL port availability |
| `ansible.builtin.include_tasks` | Includes modular task files |
| `block / rescue` | Handles failures |
| Docker | Container runtime |
| PostgreSQL | Relational database |
| Docker named volume | Persistent database storage |
| ServiceNow REST API | Execution status reporting |

## 7. Dependencies and Requirements

### Ansible collections

The following collections are required by the supplied tasks:

- `community.docker`
- `community.postgresql`

The `ansible.utils` collection is required for the IP validation expression only if that implementation is used elsewhere; the supplied calling playbook uses a regular expression instead.

### Target server requirements

- Ubuntu operating system.
- SSH connectivity.
- APT package manager.
- Privileges to install packages and configure the Docker repository.
- Privileges to manage Docker and add the connection user to the Docker group.
- Network connectivity to download Docker packages and the PostgreSQL image.
- Sufficient disk space for the Docker image and database volume.

## 8. Important Implementation Observations

### 8.1 PostgreSQL volume mount path needs verification

Current configuration:

```yaml
volumes:
  - "{{ volume_name }}:/var/lib/postgres/data"
```

The official PostgreSQL Docker image normally uses:

```text
/var/lib/postgresql/data
```

The supplied path is different. Unless the image or its configuration explicitly uses `/var/lib/postgres/data`, PostgreSQL may store its database files somewhere other than the mounted volume.

This is important because the persistence test depends on PostgreSQL actually storing its data inside the named volume.

### 8.2 Docker group modification requires privilege escalation

The task adding the user to the Docker group does not explicitly specify `become: true`.

Ensure it runs with sufficient privileges, otherwise the user modification may fail.

### 8.3 Database inserts are not idempotent

The table creation is idempotent because it uses `IF NOT EXISTS`.

However, the INSERT statement runs every time the playbook is executed. Repeated executions will add duplicate sample employee records.

Consider adding a uniqueness constraint or using an idempotent insert strategy.

### 8.4 Container is stopped at the end

The final task stops the PostgreSQL container.

Therefore, the database is not left running after a successful playbook execution.

The container and volume remain present, but the application cannot connect until the container is started again.

### 8.5 Persistence validation is a container restart test

The workflow stops and starts the same container and then queries the database.

This demonstrates that database records survive a container restart.

For a stronger persistence test, you could remove and recreate the container while reattaching the same named volume. That would verify persistence independently of the original container.

### 8.6 Docker GPG key permissions

The supplied key installation task does not explicitly set readable permissions on the resulting keyring file.

Ensure the APT process can read `/etc/apt/keyrings/docker.gpg`. A typical configuration uses mode `0644`.

### 8.7 Architecture support

The `arch_mapping` variable includes:

- `x86_64` → `amd64`
- `aarch64` → `arm64`

If the target system reports another architecture, the repository expression may fail because no mapping is defined.

### 8.8 Docker setup rescue does not explicitly stop the role

The Docker setup rescue reports the failure to ServiceNow, but it does not explicitly fail or end the play.

After a rescued task failure, Ansible can continue with subsequent tasks. Consider explicitly failing after reporting the error if PostgreSQL deployment must not proceed after an unsuccessful Docker setup.

### 8.9 ServiceNow failure messages

The outer rescue reports a generic container error, whereas the nested PostgreSQL rescue reports the detailed PostgreSQL failure.

Preserving `ansible_failed_result.msg` in the relevant failure notification makes troubleshooting easier.

## 9. Final Outcome

This use case automates the following infrastructure workflow:

1. Validate target server IP.
2. Create dynamic inventory.
3. Verify server connectivity.
4. Validate Ubuntu operating system.
5. Install Docker Engine and required packages.
6. Configure the Docker APT repository.
7. Configure Docker group access.
8. Pull PostgreSQL image.
9. Create a persistent Docker volume.
10. Deploy the PostgreSQL container.
11. Create the employees table.
12. Insert sample records.
13. Restart the container.
14. Verify database record persistence.
15. Stop the container.
16. Update ServiceNow with execution status.

**Current implementation status:** The Docker installation, PostgreSQL deployment, database operations, and container restart test are implemented. The PostgreSQL data directory mount path, Docker group privileges, and repeatable sample-data insertion should be reviewed before production use.