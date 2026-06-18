# ansible_playbooks — Cisco IOS Network Automation

Ansible playbooks and roles for automating Cisco IOS network devices.
Covers fact gathering, configuration backup, health checks, interface
configuration, and compliance verification.

---

## Prerequisites

| Requirement | Version |
|---|---|
| Python | ≥ 3.9 |
| Ansible | ≥ 8.0 |
| cisco.ios collection | ≥ 4.6 |
| ansible.netcommon collection | ≥ 5.0 |

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Install Ansible Galaxy collections:

```bash
ansible-galaxy collection install -r requirements.yml
```

---

## Repository Structure

```
.
├── ansible.cfg                   # Project-level Ansible configuration
├── get_facts.yml                 # Top-level fact-gathering playbook
├── requirements.txt              # Python dependencies
├── requirements.yml              # Ansible Galaxy collections
│
├── inventory/
│   └── hosts.yml                 # Device inventory (routers + switches)
│
├── group_vars/
│   ├── all.yml                   # Global variables (backup_dir, log_dir, …)
│   └── cisco_ios.yml             # Connection settings + vault credentials
│
├── host_vars/                    # Per-device overrides (create as needed)
│   └── <hostname>/
│       └── vault.yml             # Encrypted secrets (never commit plain-text)
│
├── playbooks/
│   ├── backup.yml                # Save running-config to timestamped files
│   ├── health_check.yml          # CPU, memory, and interface status report
│   ├── configure_interface.yml   # Set interface description and admin state
│   └── compliance_check.yml      # NTP, DNS, logging, and banner assertions
│
├── roles/
│   └── ios_base/                 # Reusable role: connectivity + fact gathering
│       ├── tasks/main.yml
│       ├── defaults/main.yml
│       └── meta/main.yml
│
├── templates/
│   └── ios_banner.j2             # Jinja2 template for IOS login banner
│
└── backups/                      # Auto-created; holds running-config backups
```

---

## Quick Start

### 1. Configure inventory

Edit `inventory/hosts.yml` and replace the placeholder hostnames/IPs with your
real devices.

### 2. Set credentials (using Ansible Vault)

```bash
# Create an encrypted vault file for each host or group
ansible-vault create host_vars/<hostname>/vault.yml
```

Add the following keys inside the vault file:

```yaml
vault_ansible_user:     your_username
vault_ansible_password: your_password
```

Create a local vault password file (excluded from git by `.gitignore`):

```bash
echo "your-vault-password" > vault_pass.txt
```

Add to `ansible.cfg`:

```ini
vault_password_file = vault_pass.txt
```

### 3. Test connectivity

```bash
ansible all -m ping
```

---

## Playbook Usage

### Gather device facts

```bash
ansible-playbook get_facts.yml
```

### Backup running configurations

```bash
ansible-playbook playbooks/backup.yml
# Backups saved to: backups/<hostname>_<YYYY-MM-DD>.cfg
```

### Health check

```bash
ansible-playbook playbooks/health_check.yml
```

### Configure an interface

```bash
ansible-playbook playbooks/configure_interface.yml \
  -e "interface_name=GigabitEthernet0/1" \
  -e "interface_desc='Uplink to core-sw1'" \
  -e "interface_state=present"
```

### Compliance check

```bash
ansible-playbook playbooks/compliance_check.yml
# Override defaults with -e if your NTP/DNS/syslog servers differ
ansible-playbook playbooks/compliance_check.yml \
  -e "required_ntp_server=10.1.0.1" \
  -e "required_dns_server=10.1.0.53" \
  -e "required_logging_host=10.1.0.10"
```

---

## Lint / Syntax Check

```bash
ansible-lint
ansible-playbook --syntax-check get_facts.yml
ansible-playbook --syntax-check playbooks/backup.yml
```

---

## Security Notes

- **Never commit plain-text credentials.** Use Ansible Vault for all passwords.
- `vault_pass.txt` and `host_vars/*/vault.yml` are excluded from git by `.gitignore`.
- Rotate credentials immediately if they are accidentally committed.
