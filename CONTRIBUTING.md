# Contributing to Ansible Network Automation Playbooks

Thank you for your interest in contributing! This document provides guidelines for contributing to this project.

## 🎯 How to Contribute

### Reporting Issues

If you find a bug or have a suggestion:

1. **Search existing issues** to avoid duplicates
2. **Create a new issue** with a clear title and description
3. **Include details**:
   - Ansible version
   - Target device OS and version
   - Steps to reproduce
   - Expected vs actual behavior
   - Error messages or logs

### Submitting Changes

1. **Fork the repository**
   ```bash
   git clone https://github.com/kikayaf/ansible_playbooks.git
   cd ansible_playbooks
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow the coding standards below
   - Test your changes thoroughly
   - Update documentation as needed

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add: Brief description of changes"
   ```

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Open a Pull Request**
   - Provide a clear description of the changes
   - Reference any related issues
   - Include testing results

## 📝 Coding Standards

### Playbook Guidelines

- Use descriptive task names
- Include comments for complex logic
- Use tags for task organization
- Implement error handling
- Follow YAML best practices

Example:
```yaml
---
- name: Configure network interfaces
  hosts: cisco_ios
  gather_facts: yes
  tags: [configuration, interfaces]
  
  tasks:
    - name: Ensure interface is configured
      cisco.ios.ios_interfaces:
        config:
          - name: GigabitEthernet0/1
            description: "Uplink to Core"
            enabled: true
      tags: [interfaces]
```

### Variable Naming

- Use lowercase with underscores: `device_hostname`
- Prefix group variables appropriately: `cisco_ios_timeout`
- Use descriptive names: `backup_directory` not `bkp_dir`

### Documentation

- Update README.md for new features
- Add comments to complex playbooks
- Document all variables in group_vars files
- Include usage examples

## 🧪 Testing

Before submitting:

1. **Syntax check**:
   ```bash
   ansible-playbook your_playbook.yml --syntax-check
   ```

2. **Dry run**:
   ```bash
   ansible-playbook your_playbook.yml --check
   ```

3. **Test in lab environment**:
   ```bash
   ansible-playbook -i inventory/hosts.ini your_playbook.yml --limit test_device
   ```

## 📋 Pull Request Checklist

- [ ] Code follows project style guidelines
- [ ] Documentation updated (README, comments, etc.)
- [ ] Playbook syntax validated
- [ ] Tested in lab environment
- [ ] No sensitive data (passwords, IPs) in commits
- [ ] Commit messages are clear and descriptive
- [ ] Related issues referenced in PR description

## 🔒 Security

- **Never commit credentials** or sensitive data
- Use Ansible Vault for secrets
- Follow security best practices
- Report security vulnerabilities privately

## 💬 Communication

- Be respectful and constructive
- Ask questions if unclear
- Provide context in discussions
- Help others when possible

## 📜 Code of Conduct

- Be welcoming and inclusive
- Respect differing viewpoints
- Accept constructive criticism gracefully
- Focus on what's best for the community

## 🎓 Resources

- [Ansible Documentation](https://docs.ansible.com/)
- [Ansible Best Practices](https://docs.ansible.com/ansible/latest/user_guide/playbooks_best_practices.html)
- [YAML Syntax](https://docs.ansible.com/ansible/latest/reference_appendices/YAMLSyntax.html)
- [Cisco IOS Collection](https://docs.ansible.com/ansible/latest/collections/cisco/ios/)

## ❓ Questions?

If you have questions about contributing, feel free to:
- Open an issue for discussion
- Review existing documentation
- Check Ansible community resources

Thank you for contributing! 🙏