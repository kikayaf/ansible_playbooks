# Ansible Playbooks — Cisco IOS Network Automation

A collection of Ansible playbooks and roles for automating Cisco IOS network device management, including fact gathering, configuration backup, and connectivity verification.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Inventory Setup](#inventory-setup)
- [Usage Examples](#usage-examples)
- [Roles](#roles)
- [Playbooks](#playbooks)
- [Tags Reference](#tags-reference)
- [Contributing](#contributing)

---

## Prerequisites

| Requirement         | Version  | Notes                                      |
|---------------------|----------|--------------------------------------------|
| Python              | ≥ 3.9    | Required by Ansible                        |
| Ansible             | ≥ 2.14   | Core automation engine                     |
| ansible-pylibssh    | ≥ 1.1    | SSH transport for network devices          |
| cisco.ios collection| ≥ 4.6    | Cisco IOS modules (`ios_facts`, etc.)      |

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/<your-org>/ansible_playbooks.git
cd ansible_playbooks
```

### 2. Create and activate a virtual environment (recommended)

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 4. Install the required Ansible collection

```bash
ansible-galaxy collection install cisco.ios
```

---

## Project Structure

```
ansible_playbooks/
├── README.md                          # This file
├── ansible.cfg                        # Ansible runtime configuration
├── .ansible-lint                      # Linting rules for code quality
├── requirements.txt                   # Python/Ansible dependencies
├── get_facts.yml                      # Legacy entry-point playbook (kept for reference)
│
├── inventory/
│   ├── hosts.yml                      # Inventory — edit with your device IPs/hostnames
│   └── group_vars/
│       └── cisco_ios.yml              # Shared variables for all Cisco IOS devices
│
├── roles/
│   ├── ios_facts_gather/              # Reusable fact-gathering role
│   │   ├── tasks/main.yml
│   │   └── defaults/main.yml
│   └── ios_backup/                    # Reusable config-backup role
│       ├── tasks/main.yml
│       └── defaults/main.yml
│
├── playbooks/
│   ├── site.yml                       # Master orchestration playbook
│   ├── gather_facts.yml               # Gather device facts
│   ├── backup_config.yml              # Backup running/startup configs
│   ├── check_connectivity.yml         # Verify device reachability
│   └── gather_config.yml              # Collect running & startup configurations
│
└── tests/
    └── syntax_check.yml               # Syntax validation playbook
```

---

## Inventory Setup

Copy and edit the provided inventory template:

```bash
cp inventory/hosts.yml inventory/hosts.local.yml   # keep local changes out of git
```

**`inventory/hosts.yml`** structure:

```yaml
all:
  children:
    cisco_ios:
      hosts:
        router1:
          ansible_host: 192.168.1.1
        switch1:
          ansible_host: 192.168.1.10
```

Set credentials via environment variables (never commit passwords):

```bash
export ANSIBLE_NET_USERNAME=admin
export ANSIBLE_NET_PASSWORD=s3cr3t
```

Or use an Ansible Vault-encrypted vars file:

```bash
ansible-vault create inventory/group_vars/cisco_ios_vault.yml
```

---

## Usage Examples

### Check device connectivity

```bash
ansible-playbook playbooks/check_connectivity.yml -i inventory/hosts.yml
```

### Gather all device facts

```bash
ansible-playbook playbooks/gather_facts.yml -i inventory/hosts.yml
```

### Gather facts for a specific host

```bash
ansible-playbook playbooks/gather_facts.yml -i inventory/hosts.yml --limit router1
```

### Gather only interface facts (using tags)

```bash
ansible-playbook playbooks/gather_facts.yml -i inventory/hosts.yml --tags interfaces
```

### Backup device configurations

```bash
ansible-playbook playbooks/backup_config.yml -i inventory/hosts.yml
```

### Run the full site playbook

```bash
ansible-playbook playbooks/site.yml -i inventory/hosts.yml
```

### Dry-run (check mode)

```bash
ansible-playbook playbooks/gather_facts.yml -i inventory/hosts.yml --check
```

### Syntax check all playbooks

```bash
ansible-playbook tests/syntax_check.yml -i inventory/hosts.yml
```

---

## Roles

### `ios_facts_gather`

Collects facts from Cisco IOS devices across multiple subsets.

| Default Variable        | Value                                   | Description                         |
|-------------------------|-----------------------------------------|-------------------------------------|
| `facts_gather_subset`   | `['interfaces', 'hardware', 'config']`  | Which fact subsets to collect       |
| `facts_output_dir`      | `./output/facts`                        | Directory to save JSON fact files   |
| `facts_save_to_file`    | `false`                                 | Whether to write facts to disk      |

### `ios_backup`

Backs up running and startup configurations to local files.

| Default Variable        | Value              | Description                          |
|-------------------------|--------------------|--------------------------------------|
| `backup_output_dir`     | `./output/backups` | Directory to store backup files      |
| `backup_running_config` | `true`             | Back up running configuration        |
| `backup_startup_config` | `true`             | Back up startup configuration        |

---

## Tags Reference

| Tag            | Description                                  |
|----------------|----------------------------------------------|
| `facts`        | All fact-gathering tasks                     |
| `interfaces`   | Interface-specific fact tasks                |
| `hardware`     | Hardware fact tasks                          |
| `config`       | Configuration fact tasks                     |
| `backup`       | Configuration backup tasks                   |
| `connectivity` | Connectivity check tasks                     |
| `debug`        | Debug/print output tasks                     |

---

## Contributing

1. Run the linter before committing: `ansible-lint`
2. Validate syntax: `ansible-playbook tests/syntax_check.yml -i inventory/hosts.yml`
3. Follow the existing role structure for new functionality
4. Use Ansible Vault for any sensitive data — never commit plaintext credentials
