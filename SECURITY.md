# Security Policy

## Supported Versions

| Version | Supported |
|---------|-----------|
| 1.0.0   | ✅ Active |

## Reporting a Vulnerability

Please **do not** open a public issue. Report vulnerabilities privately by emailing the repository maintainer. Include:

- Description of the vulnerability
- Steps to reproduce
- Potential impact

**Response timeline:**
1. Acknowledgment within 48 hours
2. Investigation within 5 business days
3. Fix or mitigation plan within 10 business days

## Best Practices

- All MLflow tracking data stays local unless configured
- Dataset is anonymized (no PII)
- Never commit model binaries with real data
- Pin dependency versions to avoid supply-chain attacks
