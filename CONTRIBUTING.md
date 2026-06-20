# Contributing to Customer Satisfaction MLOps Pipeline

First off, thank you for considering contributing! 🎉

We welcome contributions of all kinds — bug reports, feature suggestions, documentation improvements, and code changes. This guide will help you get started.

---

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Ways to Contribute](#ways-to-contribute)
- [Development Setup](#development-setup)
- [Project Structure](#project-structure)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Pull Request Process](#pull-request-process)
- [Adding a New Model](#adding-a-new-model)
- [Adding a New Evaluation Metric](#adding-a-new-evaluation-metric)
- [Reporting Bugs](#reporting-bugs)
- [Feature Requests](#feature-requests)
- [Questions & Support](#questions--support)

---

## Code of Conduct

This project adheres to a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it. Please report unacceptable behavior to the maintainers.

---

## Ways to Contribute

| Area | Description |
|------|-------------|
| 🐛 **Bug Reports** | Open an issue with clear reproduction steps |
| 💡 **Feature Requests** | Suggest improvements or new capabilities |
| 📝 **Documentation** | Fix typos, improve clarity, add examples |
| 🔧 **Code** | Fix bugs, add features, refactor |
| ⚡ **Performance** | Optimize training speed or memory usage |
| 🧪 **Tests** | Increase test coverage |
| 🌍 **Translations** | Translate README or docs |

---

## Development Setup

### Prerequisites

- Python 3.9+
- pip
- Git

### Setup

```bash
# Fork the repository first, then:
git clone https://github.com/YOUR_USERNAME/End-to-End-Customer-Satisfaction-Mlops-Project.git
cd End-to-End-Customer-Satisfaction-Mlops-Project

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# Install dev dependencies
pip install pytest pytest-cov black flake8 mypy

# Install ZenML integrations
zenml init
zenml integration install mlflow -y

# Configure ZenML stack
zenml experiment-tracker register mlflow_tracker --type=mlflow
zenml model-deployer register mlflow_deployer --type=mlflow
zenml stack register mlflow_stack \
  -m default \
  -a default \
  -o default \
  -e mlflow_tracker \
  -d mlflow_deployer
zenml stack set mlflow_stack
```

---

## Project Structure

```
├── model/              # Core ML logic (strategy pattern)
│   ├── data_cleaning.py    # Data preprocessing strategies
│   ├── model_dev.py        # Model implementations + tuner
│   └── evaluation.py       # Evaluation metrics
├── steps/              # ZenML pipeline steps
│   ├── ingest_data.py
│   ├── clean_data.py
│   ├── model_train.py
│   ├── evaluation.py
│   └── config.py
├── pipelines/          # Pipeline DAG definitions
│   ├── training_pipeline.py
│   └── deployment_pipeline.py
├── materializer/       # Custom ZenML materializers
├── tests/              # Data validation tests
└── _assets/            # Documentation images
```

---

## Coding Standards

- **Style**: Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- **Formatting**: Use [black](https://black.readthedocs.io/) (line length: 88)
- **Imports**: Sort with `isort` (stdlib → third-party → local)
- **Type Hints**: Required for all function signatures
- **Docstrings**: Use [Google-style](https://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings)

```python
def calculate_score(self, y_true: np.ndarray, y_pred: np.ndarray) -> float:
    """Calculate mean squared error between true and predicted values.

    Args:
        y_true: Ground truth target values.
        y_pred: Predicted target values.

    Returns:
        MSE score as a float.
    """
```

### Pre-commit Hook

```bash
# Run before every commit:
black .
flake8 .
pytest tests/ -v
```

---

## Testing

```bash
# Run all tests
pytest tests/ -v

# Run with coverage
pytest tests/ --cov=. --cov-report=term-missing

# Run specific test
pytest tests/data_test.py -v -k "test_shape"
```

### Test Requirements

- All new features must include tests
- Tests should not require external API access
- Data shape and leakage tests are critical
- Maintain or improve current coverage

---

## Pull Request Process

1. **Fork** the repository
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/my-feature
   # or
   git checkout -b fix/my-bug-fix
   ```
3. **Make your changes** following coding standards
4. **Run tests**:
   ```bash
   pytest tests/ -v
   ```
5. **Commit with clear messages**:
   ```bash
   git commit -m "feat: add CatBoost model support"
   git commit -m "fix: correct data leakage in train/test split"
   ```
6. **Push to your fork**:
   ```bash
   git push origin feature/my-feature
   ```
7. **Open a Pull Request** against the `master` branch
8. **Ensure CI passes** (once configured)
9. **Request review** from maintainers

### PR Title Convention

Use conventional commits:

| Prefix | Use Case |
|--------|----------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation |
| `refactor:` | Code refactoring |
| `test:` | Tests |
| `perf:` | Performance |
| `chore:` | Maintenance |

---

## Adding a New Model

1. **Create the model class** in `model/model_dev.py`:
   ```python
   class CatBoostModel(Model):
       def train(self, x_train, y_train, **kwargs):
           from catboost import CatBoostRegressor
           reg = CatBoostRegressor(**kwargs, verbose=0)
           reg.fit(x_train, y_train)
           return reg

       def optimize(self, trial, x_train, y_train, x_test, y_test):
           depth = trial.suggest_int("depth", 4, 10)
           lr = trial.suggest_loguniform("learning_rate", 1e-3, 1.0)
           reg = self.train(x_train, y_train, depth=depth, learning_rate=lr)
           return reg.score(x_test, y_test)
   ```

2. **Register in the step** (`steps/model_train.py`):
   ```python
   elif config.model_name == "catboost":
       mlflow.catboost.autolog()
       model = CatBoostModel()
   ```

3. **Add dependency** to `requirements.txt`

4. **Update the custom materializer** (`materializer/custom_materializer.py`):
   ```python
   from catboost import CatBoostRegressor
   ASSOCIATED_TYPES = ( ..., CatBoostRegressor )
   ```

5. **Add to README** feature table and benchmarks

---

## Adding a New Evaluation Metric

1. **Create the metric class** in `model/evaluation.py`:
   ```python
   class MAE(Evaluation):
       def calculate_score(self, y_true, y_pred) -> float:
           from sklearn.metrics import mean_absolute_error
           return mean_absolute_error(y_true, y_pred)
   ```

2. **Use in the evaluation step** (`steps/evaluation.py`):
   ```python
   mae_class = MAE()
   mae = mae_class.calculate_score(y_test, prediction)
   mlflow.log_metric("mae", mae)
   ```

---

## Reporting Bugs

Open an [issue](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=bug_report.md) with:

- **Clear title and description**
- **Steps to reproduce**: Include exact commands and configurations
- **Expected vs actual behavior**
- **Environment**: OS, Python version, ZenML version, MLflow version
- **Logs**: Full error traceback

---

## Feature Requests

Open a [feature request](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=feature_request.md) with:

- **Problem**: What problem does this solve?
- **Solution**: What would you like to happen?
- **Alternatives**: What alternatives have you considered?
- **Context**: Any additional context or mockups

---

## Questions & Support

- 📖 Check the [README](README.md) and [FAQ](README.md#-faq)
- 💬 Open a [Discussion](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/discussions)
- ❓ Open a [Support Issue](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new)

---

## Additional Resources

- [ZenML Documentation](https://docs.zenml.io/)
- [MLflow Documentation](https://mlflow.org/docs/)
- [Optuna Documentation](https://optuna.readthedocs.io/)
- [Streamlit Documentation](https://docs.streamlit.io/)

---

**Thank you for contributing!** 🚀

Every contribution, no matter how small, makes this project better. Happy coding!
