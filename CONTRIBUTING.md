# Contributing to ansible-playbook-collection

Thank you for your interest in contributing to ansible-playbook-collection! We welcome contributions from everyone.

## Getting Started

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/ansible-playbook-collection.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes
5. Test your changes
6. Commit your changes: `git commit -m "feat: add your feature"`
7. Push to your fork: `git push origin feature/your-feature-name`
8. Open a Pull Request

## Development Setup

```bash
# Clone the repository
git clone https://github.com/RasimAghayev/ansible-playbook-collection.git
cd ansible-playbook-collection

# Install dependencies
pip install ansible ansible-lint molecule molecule-docker yamllint

# Install collections
ansible-galaxy collection install -r requirements.yml
ansible-galaxy role install -r requirements.yml
```

## Code Standards

### Ansible Style Guide

- Follow [Ansible Best Practices](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_best_practices.html)
- Use `ansible-lint` for linting
- Use FQCN (Fully Qualified Collection Names)
- Use `when` instead of `failed_when`/`changed_when` where possible
- Use handlers for service restarts
- Make tasks idempotent
- Use `ansible.builtin.*` modules

### Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` - New role or playbook
- `fix:` - Bug fix
- `docs:` - Documentation changes
- `style:` - Formatting changes
- `refactor:` - Code refactoring
- `test:` - Adding or updating tests
- `chore:` - Maintenance tasks

Example: `feat: add PostgreSQL backup role`

### Testing

- Lint: `ansible-lint .`
- Syntax: `ansible-playbook --syntax-check playbooks/*.yml`
- Molecule: `molecule test` (per role)
- Integration: Test against real infrastructure

### Documentation

- Document all role variables in `defaults/main.yml` with descriptions
- Include README.md for each role
- Update playbook documentation
- Use `ansible-doc` for module documentation

## Pull Request Process

1. Ensure your PR passes all CI checks
2. Update documentation as needed
3. Run all validation checks
4. Request review from maintainers
5. Address review comments
6. Maintainers will merge after approval

## Reporting Issues

- Use the issue templates provided
- Provide clear reproduction steps
- Include Ansible version and OS details
- Include playbook output (with `-vvv` if needed)
- Check for existing issues before creating new ones

## Code of Conduct

Please read and follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Questions?

Feel free to open a discussion or reach out to the maintainers.