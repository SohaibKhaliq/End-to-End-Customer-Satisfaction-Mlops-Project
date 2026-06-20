# Support

Welcome to the Customer Satisfaction MLOps Pipeline support page! We're here to help.

---

## 📚 Documentation First

Before opening a support request, please check:

- 📖 **[README.md](README.md)** — installation, usage, configuration, and FAQ
- 🔍 **[Existing Issues](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues)** — search for similar problems
- 📋 **[Closed Issues](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues?q=is%3Aissue+is%3Aclosed)** — might already be resolved

---

## ❓ How to Get Help

| Channel | Best For | Response Time |
|---------|----------|---------------|
| [🐛 Bug Report](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=bug_report.md) | Confirmed bugs with reproduction steps | 2–5 days |
| [💡 Feature Request](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=feature_request.md) | New feature ideas and enhancements | 5–10 days |
| [💬 GitHub Discussions](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/discussions) | Questions, ideas, community chat | 1–3 days |
| [❓ Open Issue](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new) | General questions | 3–7 days |

---

## 🐛 Reporting Bugs

If you've found a bug:

1. **Search** existing issues to avoid duplicates
2. **Use the [Bug Report template](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=bug_report.md)**
3. **Include**:
   - Exact commands you ran
   - Full error output/traceback
   - Your environment (OS, Python version, ZenML version, MLflow version)
   - Steps to reproduce

---

## 💡 Feature Requests

Have an idea to make this better?

1. **Search** existing feature requests
2. **Use the [Feature Request template](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=feature_request.md)**
3. **Describe** the problem you're solving and your proposed solution

---

## 🚀 Quick Troubleshooting

### Pipeline fails to run

```bash
# Ensure ZenML is properly initialized
zenml init

# Ensure MLflow integration is installed
zenml integration install mlflow -y

# Verify your stack is configured
zenml stack list
zenml stack set mlflow_stack
```

### MLflow UI won't start

```bash
# Get the correct tracking URI
python -c "from zenml.integrations.mlflow.mlflow_utils import get_tracking_uri; print(get_tracking_uri())"

# Then use that URI
mlflow ui --backend-store-uri <URI>
```

### Streamlit shows "No service could be found"

The deployment pipeline must run first:

```bash
python run_deployment.py --config deploy
```

### Module not found errors

```bash
pip install -r requirements.txt --upgrade
```

---

## 📬 Contact

For security-related issues only, see [SECURITY.md](SECURITY.md).

For all other support, please use GitHub Issues or Discussions so the community can benefit from the conversation.

---

<div align="center">
  <sub>We're here to help! 💙</sub>
</div>
