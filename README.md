# CityWide Infrastructure

This repository contains the CityWide infrastructure documentation and operational references for the platform.

## Purpose
- Environment documentation and architecture references
- Deployment workflow notes and operational runbooks
- Secure configuration practices for environment variables and credentials

## Security
Credentials, tokens, SSH keys, and production secrets must never be committed to source control. Store them in your CI/CD secret store, environment variables, or a managed secret vault.

## Repository Structure
- docs/ - operational documentation and environment notes
- scripts/ - deployment and support scripts
- .gitignore - ignores local secret material and environment files
