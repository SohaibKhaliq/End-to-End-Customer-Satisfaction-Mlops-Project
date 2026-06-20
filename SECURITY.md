# Security Policy

## Supported Versions

| Version | Supported | Notes |
|---------|-----------|-------|
| 1.x (latest) | ✅ Fully supported | Active development |
| < 1.0 | ❌ Not supported | Pre-release versions |

## Reporting a Vulnerability

We take the security of this project seriously. If you discover a security vulnerability, **please do not open a public issue**.

### Disclosure Process

1. **Report privately** by emailing the repository maintainer (found in commit history)
2. **Include**:
   - Description of the vulnerability
   - Steps to reproduce (PoC preferred)
   - Potential impact
   - Suggested fix (optional)

### Response Timeline

| Step | Timeframe |
|------|-----------|
| 🔔 Acknowledgment | Within 48 hours |
| 🔍 Initial investigation | Within 5 business days |
| 🛠️ Fix or mitigation plan | Within 10 business days |
| 📢 Public disclosure | After fix is released |

## Security Best Practices

### For Users

- ✅ **Run locally**: All MLflow tracking data stays on your machine unless explicitly configured otherwise
- ✅ **Anonymized data**: The Olist dataset is fully anonymized — no PII
- ✅ **No network required**: Pipelines run fully offline — no external API calls
- ⚠️ **Pin dependencies**: Use exact versions from `requirements.txt` to avoid supply-chain attacks
- ⚠️ **Review config**: Before pointing MLflow to a remote server, verify the URI is trusted

### For Contributors

- ❌ **Never commit** credentials, API keys, or tokens
- ❌ **Never commit** `.env` files (already in `.gitignore`)
- ❌ **Never commit** model binaries containing real user data
- ✅ **Review** `saved_model/` artifacts before committing — prefer `.gitignore` entries
- ✅ **Use** `pip freeze > requirements.txt` after adding dependencies
- ✅ **Run** dependency vulnerability scanning (`pip-audit` or Dependabot)

## Known Security Considerations

| Concern | Status | Mitigation |
|---------|--------|------------|
| MLflow remote tracking | ⚠️ Optional | Only enabled if `MLFLOW_TRACKING_URI` is set; local by default |
| Model pickle deserialization | ⚠️ Risk | Only load models from trusted sources; avoid loading unknown `.pkl` files |
| Streamlit local server | ✅ Low risk | Binds to `localhost` by default; not exposed to network |
| Dataset PII | ✅ Mitigated | Olist data is anonymized; no customer names, emails, or addresses |
| Dependency vulnerabilities | ⚠️ Unknown | Run `pip-audit` regularly; Dependabot setup planned |

## Security-Related Configuration

```yaml
# config.yaml — keep these secure:
# - Do not expose MLFLOW_TRACKING_URI with remote credentials
# - Keep enable_cache: False in production to avoid cache poisoning
```

## Dependencies

We use Dependabot (planned) to automatically monitor dependency vulnerabilities. In the meantime:

```bash
# Scan for known vulnerabilities
pip install pip-audit
pip-audit
```

---

**Thank you for helping keep this project secure!** 🔒
