# Ansible Network Automation Playbooks

An Ansible automation project for managing and monitoring Cisco IOS network devices. This repository provides playbooks and configurations for gathering device information and managing network infrastructure.

## 📋 Table of Contents

- [Overview](#overview)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Playbooks](#playbooks)
- [Contributing](#contributing)

## 🎯 Overview

This project leverages Ansible to automate common network management tasks, with a focus on:

- **Device Discovery**: Gather facts and information from Cisco IOS devices
- **Inventory Management**: Organize network devices by type and function
- **Configuration Management**: Centralized variable management for device groups
- **Automation**: Streamline repetitive network operations

## 📁 Project Structure

```
ansible_playbooks/
├── README.md                          # This file
├── get_facts.yml                      # Playbook for gathering device facts
├── inventory/
│   ├── hosts.ini                      # Inventory file with device definitions
│   └── group_vars/
│       └── cisco_ios.yml             # Variables for Cisco IOS devices
```

### Key Components

- **`get_facts.yml`**: Main playbook for collecting device information
- **`inventory/hosts.ini`**: Defines target hosts and groups
- **`inventory/group_vars/cisco_ios.yml`**: Group-specific variables and connection parameters

## ✅ Prerequisites

Before using this project, ensure you have:

- **Ansible** 2.9 or higher installed
- **Python** 3.6 or higher
- **Network device access**: SSH connectivity to target Cisco IOS devices
- **Credentials**: Valid username/password or SSH keys for device authentication

### Required Ansible Collections

```bash
ansible-galaxy collection install cisco.ios
ansible-galaxy collection install ansible.netcommon
```

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/kikayaf/ansible_playbooks.git
   cd ansible_playbooks
   ```

2. **Install Ansible** (if not already installed):
   ```bash
   # On Ubuntu/Debian
   sudo apt update
   sudo apt install ansible

   # On macOS
   brew install ansible

   # Using pip
   pip install ansible
   ```

3. **Install required collections**:
   ```bash
   ansible-galaxy collection install -r requirements.yml
   ```

## ⚙️ Configuration

### 1. Update Inventory

Edit `inventory/hosts.ini` to add your network devices:

```ini
[cisco_ios]
router1 ansible_host=192.168.1.1
switch1 ansible_host=192.168.1.2
```

### 2. Configure Group Variables

Update `inventory/group_vars/cisco_ios.yml` with your connection settings:

```yaml
ansible_connection: network_cli
ansible_network_os: ios
ansible_user: admin
ansible_password: "{{ vault_password }}"  # Use Ansible Vault for secrets
ansible_become: yes
ansible_become_method: enable
```

### 3. Secure Credentials (Recommended)

Use Ansible Vault to encrypt sensitive information:

```bash
# Create encrypted vault file
ansible-vault create inventory/group_vars/vault.yml

# Add your credentials
vault_password: your_secure_password
```

## 📖 Usage

### Running Playbooks

Execute the fact-gathering playbook:

```bash
# Basic execution
ansible-playbook -i inventory/hosts.ini get_facts.yml

# With vault password
ansible-playbook -i inventory/hosts.ini get_facts.yml --ask-vault-pass

# Limit to specific hosts
ansible-playbook -i inventory/hosts.ini get_facts.yml --limit router1

# Verbose mode for debugging
ansible-playbook -i inventory/hosts.ini get_facts.yml -vvv
```

### Common Commands

```bash
# Test connectivity
ansible -i inventory/hosts.ini cisco_ios -m ping

# Check Ansible version
ansible --version

# List all hosts in inventory
ansible-inventory -i inventory/hosts.ini --list

# Validate playbook syntax
ansible-playbook get_facts.yml --syntax-check
```

## 📚 Playbooks

### get_facts.yml

Gathers comprehensive information from Cisco IOS devices including:
- Device hostname and version
- Interface configurations and status
- Routing information
- Hardware details

**Example output**: Facts are displayed in JSON format and can be saved for documentation or monitoring purposes.

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-playbook`)
3. Commit your changes (`git commit -am 'Add new playbook'`)
4. Push to the branch (`git push origin feature/new-playbook`)
5. Open a Pull Request

## 📝 Best Practices

- **Use Ansible Vault** for all sensitive credentials
- **Test playbooks** in a lab environment before production use
- **Version control** all configuration changes
- **Document** custom playbooks and variables
- **Use tags** in playbooks for selective execution
- **Implement idempotency** in all automation tasks

## 🔒 Security Notes

- Never commit plaintext passwords to version control
- Use SSH keys where possible instead of passwords
- Implement role-based access control (RBAC) on network devices
- Regularly rotate credentials
- Use Ansible Vault for sensitive data

## 📄 License

This project is provided as-is for educational and operational purposes.

## 📧 Support

For issues, questions, or contributions, please open an issue in the GitHub repository.

---

**Happy Automating! 🚀**