# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| 1.x.x   | :white_check_mark: |
| < 1.0   | :x:                |

## Reporting a Vulnerability

We take security vulnerabilities seriously. If you discover a security vulnerability in any of our Ansible playbooks or roles, please report it responsibly.

### How to Report

**Please do NOT report security vulnerabilities through public GitHub issues.**

Instead, please email us at **security@rasimaghayev.com** with:

1. Description of the vulnerability
2. Affected playbook/role
3. Steps to reproduce
4. Potential impact
5. Any suggested fixes

We will acknowledge receipt within 48 hours and provide a more detailed response within 7 days.

### Disclosure Process

1. Vulnerability reported privately
2. We validate and assess the impact
3. We develop and test a fix
4. We release updated roles/playbooks
5. We publicly disclose after users have time to upgrade

## Security Best Practices for Ansible

- Use Ansible Vault for all secrets
- Never commit unencrypted secrets
- Use `no_log: true` for sensitive tasks
- Implement least privilege in roles
- Validate all inputs
- Use `become` only when necessary
- Sign collections with GPG
- Scan with ansible-lint security rules
- Regular dependency updates

## Scope

This security policy applies to all playbooks, roles, collections, and plugins in this repository.