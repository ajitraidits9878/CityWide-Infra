# Secure Credential Handling

This repository intentionally does not contain production credentials, API tokens, SSH keys, or environment-specific secrets.

Use the following secure pattern for all environments:

- Keep credentials in GitHub Actions secrets, Azure Key Vault, HashiCorp Vault, or a platform secret manager.
- Store .env files locally and exclude them via .gitignore.
- Rotate credentials and invalidate leaked tokens immediately.
- Review repository history before sharing or publishing a branch.
