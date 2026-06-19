# Ansible Playbooks

A focused Ansible automation project for managing **Cisco IOS network devices** and **Linux/Unix servers** from a single control node. It ships with a working playbook that gathers interface-level facts from Cisco routers and switches, plus a ready-to-extend inventory for general server management.

---

## Table of Contents

- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Directory Structure](#directory-structure)
- [Inventory Setup](#inventory-setup)
  - [Cisco IOS Devices — `hosts.ini`](#cisco-ios-devices--hostsini)
  - [Servers — `servers.ini`](#servers--serversini)
- [Group Variables](#group-variables)
- [Usage Examples](#usage-examples)
- [Vault & Security](#vault--security)
- [Troubleshooting](#troubleshooting)
- [Contributing & Future Work](#contributing--future-work)
- [Author](#author)

---

## Prerequisites

| Requirement | Version / Notes |
|---|---|
| **Ansible** | 2.9 or later (2.12+ recommended) |
| **Python** | 3.8 or later |
| **`cisco.ios` collection** | Provides `ios_facts` and other IOS modules |
| **SSH access** | Control node must be able to reach all target devices on port 22 |

Install the required Ansible collection before running any playbooks:

```bash
ansible-galaxy collection install cisco.ios
```

To pin the collection version and make your setup reproducible, create a `requirements.yml` file:

```yaml
# requirements.yml
collections:
  - name: cisco.ios
    version: ">=4.0.0"
```

Then install from it:

```bash
ansible-galaxy collection install -r requirements.yml
```

---

## Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/kikayaf/ansible_playbooks.git
cd ansible_playbooks

# 2. Install the Cisco IOS collection
ansible-galaxy collection install cisco.ios

# 3. Edit the inventory with your real device details
#    (replace example IPs, usernames, and passwords)
nano inventory/hosts.ini

# 4. Run the fact-gathering playbook
ansible-playbook -i inventory/hosts.ini get_facts.yml

# 5. If any passwords are vault-encrypted, add the vault flag
ansible-playbook -i inventory/hosts.ini get_facts.yml --ask-vault-pass
```

---

## Directory Structure

```
ansible_playbooks/
├── README.md                        # This file
├── get_facts.yml                    # Playbook: gathers Cisco IOS interface facts
└── inventory/
    ├── hosts.ini                    # Cisco IOS device inventory ([cisco_ios] group)
    ├── servers.ini                  # General server inventory ([servers] group)
    └── group_vars/
        └── cisco_ios.yml            # Shared connection variables for all IOS devices
```

---

## Inventory Setup

### Cisco IOS Devices — `hosts.ini`

Add one line per device under `[cisco_ios]`. The three required per-host variables are:

| Variable | Description |
|---|---|
| `ansible_host` | IP address or FQDN Ansible connects to |
| `ansible_user` | SSH login username |
| `ansible_password` | SSH login password (plaintext or vault-encrypted) |

**Example:**

```ini
[cisco_ios]
router1   ansible_host=192.168.1.1   ansible_user=admin   ansible_password=cisco123
router2   ansible_host=192.168.1.2   ansible_user=admin   ansible_password=cisco123
switch1   ansible_host=192.168.1.10  ansible_user=netops  ansible_password=!vault |
          $ANSIBLE_VAULT;1.1;AES256
          <your vault-encrypted string here>
```

Connection defaults (`ansible_connection`, `ansible_network_os`, `ansible_port`) are set centrally in `inventory/group_vars/cisco_ios.yml` — you do not need to repeat them per host.

To use shared credentials for all devices, uncomment the group-level block:

```ini
[cisco_ios:vars]
ansible_user=admin
ansible_password=cisco123

# Enable mode / privilege escalation:
# ansible_become=yes
# ansible_become_method=enable
# ansible_become_password=enable_secret
```

---

### Servers — `servers.ini`

Add one line per server under `[servers]`. This group is ready for future playbooks; no playbook currently targets it.

```ini
[servers]
webserver1   ansible_host=10.0.0.50   ansible_user=ubuntu   ansible_password=changeme

[servers:vars]
ansible_connection=ssh
ansible_port=22

# Prefer key-based auth in production:
# ansible_ssh_private_key_file=~/.ssh/id_rsa

# Enable sudo if needed:
# ansible_become=yes
# ansible_become_method=sudo
# ansible_become_password=sudo_secret
```

> **Tip:** For servers, SSH key-based authentication is strongly preferred over passwords. Set `ansible_ssh_private_key_file` at the group or host level instead of storing a password in the inventory file.

---

## Group Variables

`inventory/group_vars/cisco_ios.yml` centralises connection settings for every host in the `[cisco_ios]` group. Host-level variables always take precedence and can override anything here.

| Variable | Value | Purpose |
|---|---|---|
| `ansible_connection` | `network_cli` | SSH-based CLI transport — required for all `ios_*` modules |
| `ansible_network_os` | `ios` | Selects the IOS parser and module set |
| `ansible_port` | `22` | SSH port; change to `23` for legacy Telnet-only devices |

Optional settings (uncomment as needed):

```yaml
# Shared credentials (if all devices use the same login)
# ansible_user: admin
# ansible_password: !vault | <encrypted string>

# Privilege escalation (enable mode)
# ansible_become: yes
# ansible_become_method: enable
# ansible_become_password: !vault | <encrypted string>

# Increase if devices are slow during SSH negotiation
# ansible_command_timeout: 30
```

---

## Usage Examples

### Gather interface facts from all Cisco IOS devices

```bash
ansible-playbook -i inventory/hosts.ini get_facts.yml
```

### Gather facts using a vault-encrypted password

```bash
ansible-playbook -i inventory/hosts.ini get_facts.yml --ask-vault-pass
```

### Target a single device instead of the whole group

```bash
ansible-playbook -i inventory/hosts.ini get_facts.yml --limit router1
```

### Dry-run (check mode) — shows what would happen without making changes

```bash
ansible-playbook -i inventory/hosts.ini get_facts.yml --check
```

### Increase verbosity for debugging

```bash
# -v for task output, -vvv for connection-level debug info
ansible-playbook -i inventory/hosts.ini get_facts.yml -vvv
```

### Test connectivity to all Cisco devices (ping module equivalent)

```bash
ansible cisco_ios -i inventory/hosts.ini -m ios_facts -a "gather_subset=min"
```

---

## Vault & Security

### Why vault?

The inventory files ship with **example plaintext passwords** (`cisco123`, `changeme`). These must be replaced before using this project against real infrastructure. `ansible-vault` lets you store encrypted credential strings directly in your inventory files so they are never exposed in plain text.

### Encrypt a password string

```bash
ansible-vault encrypt_string 'your_real_password' --name 'ansible_password'
```

This outputs something like:

```
ansible_password: !vault |
          $ANSIBLE_VAULT;1.1;AES256
          66386134653765386232383236303332...
```

Paste the full block (including `!vault |` and the indented ciphertext) as the value for `ansible_password` in your inventory file.

### Create or edit a vault-encrypted file

```bash
# Create a new encrypted file
ansible-vault create inventory/group_vars/vault.yml

# Edit an existing encrypted file
ansible-vault edit inventory/group_vars/vault.yml
```

### Run a playbook with vault

```bash
# Prompt for the vault password at runtime
ansible-playbook -i inventory/hosts.ini get_facts.yml --ask-vault-pass

# Use a vault password file (useful for CI/CD)
ansible-playbook -i inventory/hosts.ini get_facts.yml --vault-password-file ~/.vault_pass
```

### Additional security recommendations

- **Commit `.vault_pass` files to `.gitignore`** — never check vault password files into version control.
- **Use SSH keys for servers** — set `ansible_ssh_private_key_file` instead of `ansible_password` in `servers.ini`.
- **Rotate default credentials** — the example passwords (`cisco123`, `changeme`) are placeholders; replace them immediately.

---

## Troubleshooting

### `ERROR! couldn't resolve module/action 'ios_facts'`

The `cisco.ios` collection is not installed. Run:

```bash
ansible-galaxy collection install cisco.ios
```

---

### `SSH connection failed` / `Network unreachable`

1. Verify `ansible_host` in `hosts.ini` is the correct IP for your device.
2. Confirm you can SSH to the device manually from the control node:
   ```bash
   ssh admin@192.168.1.1
   ```
3. Check that the device has SSH enabled and that your user has SSH access:
   ```
   Router# show ip ssh
   Router# show run | include username
   ```
4. If the device only supports older key exchange algorithms, add to `ansible.cfg`:
   ```ini
   [ssh_connection]
   ssh_args = -o KexAlgorithms=+diffie-hellman-group-exchange-sha1
   ```

---

### `Authentication failed` / `Invalid credentials`

- Double-check `ansible_user` and `ansible_password` for that host.
- If the password is vault-encrypted, ensure you're passing `--ask-vault-pass` (or a vault password file).
- Confirm the password hasn't expired on the device.

---

### `Timeout waiting for privilege escalation prompt`

Your device requires entering `enable` mode and the become password is wrong or missing. In `hosts.ini` or `cisco_ios.yml`:

```ini
ansible_become=yes
ansible_become_method=enable
ansible_become_password=your_enable_secret
```

---

### `[WARNING]: Platform linux on host ... is using the discovered Python interpreter`

This warning appears on newer Ansible versions targeting Linux servers. It is harmless, but you can suppress it by pinning the interpreter in `servers.ini`:

```ini
[servers:vars]
ansible_python_interpreter=/usr/bin/python3
```

---

### `UNREACHABLE! connection timed out`

- Verify the device IP and that no firewall is blocking port 22.
- Try increasing the connection timeout in a local `ansible.cfg`:
  ```ini
  [defaults]
  timeout = 30
  ```

---

## Contributing & Future Work

Contributions and suggestions are welcome. Some areas identified for future development:

- **`host_vars/` directory** — move per-device variables out of `hosts.ini` into individual `inventory/host_vars/<hostname>.yml` files for better scalability and easier vault management.
- **Server playbooks** — add playbooks targeting the `[servers]` group (e.g., package updates, SSH hardening, user management).
- **Ansible roles** — refactor repeated logic into reusable roles under a `roles/` directory (e.g., `cisco_config`, `linux_hardening`).
- **`ansible.cfg`** — add a project-level config file to set inventory path, disable retry files, and tune SSH options.
- **CI/CD** — add a GitHub Actions workflow to run `ansible-lint` and `ansible-playbook --syntax-check` on every pull request.
- **Output saving** — extend `get_facts.yml` to write collected facts to `output/{{ inventory_hostname }}_facts.json` for audit trails.

To contribute, fork the repository, create a feature branch, and open a pull request against `main`.

---

## Author

**kikayaf** — [github.com/kikayaf](https://github.com/kikayaf)
