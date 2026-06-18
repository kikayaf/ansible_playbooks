# Setup Guide

This guide walks you through setting up the Ansible Network Automation project from scratch.

## 📋 Prerequisites Checklist

Before starting, ensure you have:

- [ ] Ansible 2.9+ installed
- [ ] Python 3.6+ installed
- [ ] SSH access to network devices
- [ ] Valid credentials for device access
- [ ] Git installed (for version control)

## 🚀 Quick Start

### 1. Initial Setup

```bash
# Clone the repository
git clone https://github.com/kikayaf/ansible_playbooks.git
cd ansible_playbooks

# Install Ansible (if needed)
pip install ansible

# Install required collections
ansible-galaxy collection install -r requirements.yml
```

### 2. Configure Inventory

```bash
# Copy example inventory file
cp inventory/hosts.ini.example inventory/hosts.ini

# Edit with your devices
nano inventory/hosts.ini
```

Add your devices:
```ini
[cisco_ios]
router1 ansible_host=192.168.1.1
switch1 ansible_host=192.168.1.2
```

### 3. Configure Group Variables

```bash
# Copy example group vars
cp inventory/group_vars/cisco_ios.yml.example inventory/group_vars/cisco_ios.yml

# Edit with your settings
nano inventory/group_vars/cisco_ios.yml
```

### 4. Set Up Credentials (Secure Method)

```bash
# Create vault file for passwords
ansible-vault create inventory/group_vars/vault.yml
```

Add your credentials:
```yaml
vault_cisco_password: "your_device_password"
vault_enable_password: "your_enable_password"
```

Update `cisco_ios.yml` to reference vault:
```yaml
ansible_password: "{{ vault_cisco_password }}"
ansible_become_password: "{{ vault_enable_password }}"
```

### 5. Test Connection

```bash
# Test connectivity to devices
ansible -i inventory/hosts.ini cisco_ios -m ping --ask-vault-pass

# Expected output:
# router1 | SUCCESS => {
#     "changed": false,
#     "ping": "pong"
# }
```

## 🔧 Detailed Configuration

### Ansible Configuration

The `ansible.cfg` file contains default settings. Key configurations:

```ini
[defaults]
inventory = ./inventory/hosts.ini
host_key_checking = False
timeout = 30

[privilege_escalation]
become = True
become_method = enable
```

### SSH Key Authentication (Recommended)

Instead of passwords, use SSH keys:

```bash
# Generate SSH key pair
ssh-keygen -t rsa -b 4096 -f ~/.ssh/ansible_network

# Copy public key to devices (device-specific method)
# For Cisco IOS, configure on device:
# ip ssh pubkey-chain
#   username admin
#     key-string
#       [paste public key here]
#     exit
#   exit
```

Update `cisco_ios.yml`:
```yaml
ansible_ssh_private_key_file: ~/.ssh/ansible_network
```

### Device-Specific Settings

For devices requiring special settings, use host variables:

```ini
[cisco_ios]
router1 ansible_host=192.168.1.1 ansible_port=22
switch1 ansible_host=192.168.1.2 ansible_port=2222
```

## 🧪 Testing Your Setup

### 1. Syntax Check

```bash
ansible-playbook playbooks/get_facts.yml --syntax-check
```

### 2. Dry Run

```bash
ansible-playbook -i inventory/hosts.ini playbooks/get_facts.yml --check
```

### 3. Run Against Single Device

```bash
ansible-playbook -i inventory/hosts.ini playbooks/get_facts.yml --limit router1 --ask-vault-pass
```

### 4. Full Execution

```bash
ansible-playbook -i inventory/hosts.ini playbooks/get_facts.yml --ask-vault-pass
```

## 🐛 Troubleshooting

### Connection Issues

**Problem**: `Failed to connect to the host via ssh`

**Solutions**:
```bash
# Check SSH connectivity
ssh admin@192.168.1.1

# Verify credentials
ansible -i inventory/hosts.ini router1 -m ping -vvv

# Check ansible.cfg settings
ansible-config dump | grep -i ssh
```

### Authentication Failures

**Problem**: `Authentication failed`

**Solutions**:
- Verify username/password in group_vars
- Check enable password if required
- Ensure user has proper privileges
- Try interactive mode: `ansible-playbook ... --ask-pass --ask-become-pass`

### Module Not Found

**Problem**: `module not found: cisco.ios.ios_facts`

**Solution**:
```bash
# Reinstall collections
ansible-galaxy collection install cisco.ios --force
ansible-galaxy collection list
```

### Timeout Issues

**Problem**: `Connection timeout`

**Solutions**:
```yaml
# Increase timeout in group_vars/cisco_ios.yml
ansible_command_timeout: 60
ansible_connect_timeout: 60
```

## 📚 Next Steps

After setup:

1. **Run fact gathering**: `ansible-playbook -i inventory/hosts.ini playbooks/get_facts.yml`
2. **Backup configurations**: `ansible-playbook -i inventory/hosts.ini playbooks/backup_config.yml`
3. **Review output**: Check `device_facts/` and `backups/` directories
4. **Create custom playbooks**: Use examples as templates
5. **Explore advanced features**: Check Ansible documentation

## 🔒 Security Best Practices

1. **Never commit credentials** to version control
2. **Use Ansible Vault** for all sensitive data
3. **Restrict file permissions**: `chmod 600 inventory/group_vars/vault.yml`
4. **Use SSH keys** instead of passwords when possible
5. **Rotate credentials** regularly
6. **Audit access logs** on network devices

## 📖 Additional Resources

- [Ansible Network Automation Guide](https://docs.ansible.com/ansible/latest/network/index.html)
- [Cisco IOS Module Documentation](https://docs.ansible.com/ansible/latest/collections/cisco/ios/)
- [Ansible Vault Guide](https://docs.ansible.com/ansible/latest/user_guide/vault.html)
- [Network Automation Best Practices](https://docs.ansible.com/ansible/latest/network/user_guide/network_best_practices_2.5.html)

## ❓ Getting Help

If you encounter issues:

1. Check this guide's troubleshooting section
2. Review Ansible documentation
3. Enable verbose mode: `-vvv`
4. Open an issue on GitHub with details

---

**Ready to automate! 🚀**