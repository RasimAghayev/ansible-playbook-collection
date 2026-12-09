## Description

Please include a summary of the changes and the related issue. Please also include relevant motivation and context.

Fixes # (issue)

## Type of Change

- [ ] New role
- [ ] New playbook
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] Improvement to existing role/playbook
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Collection update
- [ ] Molecule test addition
- [ ] CI/CD changes

## Testing

Please describe the tests you ran to verify your changes:

- [ ] Lint: `ansible-lint .`
- [ ] Syntax: `ansible-playbook --syntax-check playbooks/*.yml`
- [ ] Molecule: `molecule test` (for affected roles)
- [ ] Integration: Tested against test infrastructure
- [ ] Idempotency: Verified playbook runs cleanly twice

## Checklist

- [ ] My code follows Ansible best practices
- [ ] I have performed a self-review of my code
- [ ] I have commented complex tasks
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new lint warnings
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing tests pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] FQCN used for all modules
- [ ] Handlers used for service restarts
- [ ] Variables documented in defaults/main.yml
- [ ] Role has meta/main.yml with galaxy info
- [ ] Molecule scenarios cover the changes

## Screenshots (if applicable)

## Additional Notes