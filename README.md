# ansible-playbook-collection

A curated collection of Ansible playbooks, roles, and collections for infrastructure automation and application deployment.

## Features

- Reusable Ansible roles for common tasks
- Complete playbooks for application deployment
- Molecule testing for roles
- Ansible Lint integration
- Galaxy publishing workflow
- Multi-platform support (Linux, Windows)
- Vault encryption for secrets

## Structure

```
.
├── playbooks/               # Complete playbooks
│   ├── deploy-webapp.yml
│   ├── configure-server.yml
│   ├── setup-kubernetes.yml
│   └── disaster-recovery.yml
├── roles/                   # Reusable roles
│   ├── common/
│   ├── docker/
│   ├── kubernetes/
│   ├── nginx/
│   ├── postgresql/
│   ├── redis/
│   ├── monitoring/
│   └── security/
├── collections/             # Ansible Collections
│   └── infrastructure/
├── molecule/                # Molecule test scenarios
├── inventory/               # Sample inventories
│   ├── dev/
│   ├── staging/
│   └── prod/
├── vars/                    # Variable files
├── vault/                   # Encrypted secrets (example)
├── library/                 # Custom modules
├── filter_plugins/          # Custom filters
└── tests/                   # Integration tests
```

## Quick Start

### Install Requirements

```bash
# Install Ansible
pip install ansible ansible-lint molecule molecule-docker

# Install collections
ansible-galaxy collection install -r requirements.yml
ansible-galaxy role install -r requirements.yml
```

### Run a Playbook

```bash
# Deploy web application
ansible-playbook -i inventory/dev playbooks/deploy-webapp.yml

# Configure server
ansible-playbook -i inventory/prod playbooks/configure-server.yml --ask-vault-pass
```

### Test Roles with Molecule

```bash
cd roles/nginx
molecule test
```

## Roles

| Role | Description | Platforms |
|------|-------------|-----------|
| common | Base system configuration | Linux, Windows |
| docker | Docker installation and configuration | Linux |
| kubernetes | Kubernetes cluster setup | Linux |
| nginx | Nginx web server/reverse proxy | Linux |
| postgresql | PostgreSQL database server | Linux |
| redis | Redis cache server | Linux |
| monitoring | Prometheus, Grafana, Alertmanager | Linux |
| security | Hardening, auditd, fail2ban | Linux |

## Best Practices Implemented

- ✅ Role-based organization
- ✅ Molecule testing
- ✅ Ansible Lint compliance
- ✅ Galaxy metadata
- ✅ Vault for secrets
- ✅ Idempotent tasks
- ✅ Handler notifications
- ✅ Variable precedence

## Development

### Prerequisites

- Ansible 2.15+
- Python 3.10+
- Molecule 24+
- Docker/Podman (for Molecule)

### Validation

```bash
# Lint playbooks and roles
ansible-lint .

# Syntax check
ansible-playbook --syntax-check playbooks/deploy-webapp.yml

# Run Molecule tests
molecule test

# Run integration tests
ansible-playbook -i inventory/test tests/integration.yml
```

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

See [SUPPORT.md](SUPPORT.md) for support information.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a history of changes.