# Security Policy

BayagWare encourages responsible security practices appropriate to each project's requirements.

### Security Principles

- Validate external input.
- Apply least-privilege access.
- Protect credentials and sensitive information.
- Avoid committing secrets.
- Review dependency vulnerabilities.
- Maintain appropriate access controls.
- Document security limitations.
- Encourage responsible vulnerability disclosure.

### Zero Trust

External inputs should not be trusted automatically. Neither should undocumented assumptions, unverified dependencies, or code described as probably safe.

### Incident Response

Security incidents should be handled through appropriate containment, investigation, remediation, and documentation. Deleting the relevant error message is not considered incident resolution.

### Credential Management

Passwords, access tokens, private keys, and other sensitive credentials must be handled responsibly. A public repository is not a credential backup service.

## Reporting vulnerabilities

Use private vulnerability reporting on the affected repository if enabled. Otherwise contact a maintainer privately through an available channel. Do not publish exploit details or secrets in public issues. No response-time guarantee is implied.

---

[Documentation index](README.md)
