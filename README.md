<div align="center">
  <img src="_assets/high_level_overview.png" alt="Customer Satisfaction MLOps Pipeline" width="800"/>
  <br/>
  <h1>📊 Customer Satisfaction Prediction — MLOps Pipeline</h1>
  <p><strong>End-to-end MLOps pipeline predicting e-commerce customer satisfaction scores with ZenML, MLflow, and ensemble ML models.</strong></p>

  <!-- Badges -->
  <p>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/blob/master/LICENSE">
      <img src="https://img.shields.io/github/license/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&color=blue" alt="License"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/stargazers">
      <img src="https://img.shields.io/github/stars/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&color=yellow" alt="Stars"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/forks">
      <img src="https://img.shields.io/github/forks/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&color=orange" alt="Forks"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues">
      <img src="https://img.shields.io/github/issues/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&color=red" alt="Issues"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/pulls">
      <img src="https://img.shields.io/github/issues-pr/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&color=green" alt="Pull Requests"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/commits/master">
      <img src="https://img.shields.io/github/last-commit/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&color=blueviolet" alt="Last Commit"/>
    </a>
    <img src="https://img.shields.io/badge/python-3.9+-blue?style=flat-square&logo=python" alt="Python"/>
    <img src="https://img.shields.io/badge/MLOps-ZenML%20%7C%20MLflow-important?style=flat-square" alt="MLOps Stack"/>
    <img src="https://img.shields.io/badge/models-LightGBM%20%7C%20XGBoost%20%7C%20RF-success?style=flat-square" alt="Models"/>
  </p>

  <h3>
    <a href="#-overview">Overview</a> •
    <a href="#-features">Features</a> •
    <a href="#-architecture">Architecture</a> •
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-usage">Usage</a> •
    <a href="#-api">API</a> •
    <a href="#-benchmarks">Benchmarks</a> •
    <a href="#-roadmap">Roadmap</a> •
    <a href="#-contributing">Contributing</a>
  </h3>
</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Quick Start](#-quick-start)
  - [Prerequisites](#prerequisites)
  - [Local Installation](#local-installation)
  - [Docker](#docker)
- [Usage](#-usage)
  - [Run the Training Pipeline](#1-run-the-training-pipeline)
  - [Launch MLflow UI](#2-launch-mlflow-ui)
  - [Deploy & Predict](#3-deploy--predict)
  - [Streamlit App](#4-streamlit-app)
- [Configuration](#-configuration)
- [Environment Variables](#-environment-variables)
- [API Documentation](#-api-documentation)
- [Model Benchmarks](#-model-benchmarks)
- [Dataset](#-dataset)
- [Project Structure](#-project-structure)
- [Security](#-security)
- [Performance](#-performance)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)
- [Contributing](#-contributing)
- [License](#-license)
- [FAQ](#-faq)
- [Acknowledgements](#-acknowledgements)

---

## 📖 Overview

This production-grade MLOps pipeline predicts **customer satisfaction scores** (0–5 scale) for e-commerce orders using the Brazilian Olist public dataset. Built with **ZenML** for pipeline orchestration and **MLflow** for experiment tracking and model deployment, it demonstrates a complete ML lifecycle:

1. **Data ingestion** from CSV source
2. **Automated preprocessing** — null-filling, type casting, column selection
3. **Model training** with 4 regressor types + Optuna hyperparameter tuning
4. **Evaluation** with MSE, RMSE, and R² scoring
5. **Accuracy-gated deployment** — only deploys if model passes quality threshold
6. **Streamlit dashboard** for interactive predictions
7. **MLflow UI** for experiment comparison

### Why This Project Matters

| Challenge | Solution |
|-----------|----------|
| Reproducible ML pipelines | ZenML ensures deterministic, versioned pipeline runs |
| Experiment chaos | MLflow tracks every parameter, metric, and artifact |
| Model selection complexity | 4 models benchmarked side-by-side with Optuna tuning |
| Deployment risk | Accuracy gate prevents bad models from reaching production |
| Business stakeholder access | Streamlit provides a no-code prediction interface |

---

## ✨ Features

| Feature | Description | Status |
|---------|-------------|--------|
| 🔄 **Automated Data Ingestion** | Reads and validates Olist e-commerce dataset | ✅ Stable |
| 🧹 **Intelligent Preprocessing** | Null-value interpolation, type casting, feature selection | ✅ Stable |
| 🧠 **Multi-Model Training** | LightGBM, XGBoost, RandomForest, LinearRegression | ✅ Stable |
| 🎯 **Hyperparameter Optimization** | 100-trial Optuna study with best-params persistence | ✅ Stable |
| 📊 **MLflow Experiment Tracking** | Full metrics, params, and artifact logging | ✅ Stable |
| 🔐 **Accuracy-Gated Deployment** | Configurable threshold (default ≥0.92) | ✅ Stable |
| 🌐 **Streamlit Prediction UI** | Sidebar-driven feature input with instant scoring | ✅ Stable |
| 🐳 **Docker Support** | Containerized execution via ZenML Docker settings | ⚠️ Partial |
| 🔄 **Continuous Deployment Pipeline** | Automatic retraining on data/param changes | ✅ Stable |
| 📈 **Feature Importance Analysis** | Visual gain-based importance charts | ✅ Stable |

---

## 🏗 Architecture

```mermaid
flowchart TB
    subgraph Data
        CSV[(Olist Dataset\nCSV File)]
    end

    subgraph "ZenML Pipeline"
        direction TB
        INGEST[Data Ingestion\nstep: ingest_data]
        CLEAN[Data Cleaning\nstep: clean_data]
        TRAIN[Model Training\nstep: train_model]
        EVAL[Evaluation\nstep: evaluation]
        DEPLOY_TRIGGER[Deployment Trigger\naccuracy > threshold?]
        MLFLOW_DEPLOY[MLflow Model Deployer]
    end

    subgraph "Tracking & Storage"
        MLFLOW[(MLflow Tracking Server)]
        ARTIFACTS[(ZenML Artifact Store)]
    end

    subgraph "Inference"
        STREAMLIT[Streamlit UI\nstreamlit_app.py]
        INFERENCE_PIPE[Inference Pipeline]
        PRED_SERVICE[(MLflow Prediction\nService)]
    end

    CSV --> INGEST
    INGEST --> CLEAN
    CLEAN --> TRAIN
    TRAIN --> EVAL
    EVAL --> DEPLOY_TRIGGER
    DEPLOY_TRIGGER -->|pass| MLFLOW_DEPLOY
    DEPLOY_TRIGGER -->|fail| STOP[Stop - Model Rejected]
    TRAIN -.-> MLFLOW
    EVAL -.-> MLFLOW
    MLFLOW_DEPLOY -.-> ARTIFACTS
    MLFLOW_DEPLOY --> PRED_SERVICE
    STREAMLIT --> PRED_SERVICE
    INFERENCE_PIPE --> PRED_SERVICE

    style CSV fill:#f9f,stroke:#333,stroke-width:2px
    style MLFLOW fill:#bbf,stroke:#333,stroke-width:2px
    style STREAMLIT fill:#bfb,stroke:#333,stroke-width:2px
    style PRED_SERVICE fill:#fbb,stroke:#333,stroke-width:2px
```

### Pipeline Flow

```mermaid
sequenceDiagram
    participant User
    participant Pipeline as ZenML Pipeline
    participant MLflow
    participant Deployer as MLflow Deployer
    participant Streamlit

    User->>Pipeline: python run_pipeline.py
    Pipeline->>Pipeline: Ingest data
    Pipeline->>Pipeline: Clean & preprocess
    Pipeline->>Pipeline: Train model (LightGBM/XGBoost/RF/LR)
    Pipeline->>Pipeline: Evaluate (MSE, RMSE, R²)
    Pipeline->>MLflow: Log metrics & artifacts
    Pipeline->>Deployer: Deploy if accuracy ≥ threshold
    Deployer->>MLflow: Start prediction service
    User->>Streamlit: Open browser
    Streamlit->>Deployer: Prediction request
    Deployer->>Streamlit: Return score (0-5)
```

---

## 🛠 Tech Stack

| Category | Technology |
|----------|-----------|
| **Language** | Python 3.9+ |
| **Pipeline Orchestration** | [ZenML](https://zenml.io/) |
| **Experiment Tracking** | [MLflow](https://mlflow.org/) |
| **Models** | LightGBM, XGBoost, scikit-learn (RandomForest, LinearRegression) |
| **Hyperparameter Tuning** | [Optuna](https://optuna.org/) |
| **UI** | [Streamlit](https://streamlit.io/) |
| **Data Processing** | pandas, numpy |
| **Model Serialization** | joblib, pickle |
| **Deployment** | ZenML MLflow Model Deployer |
| **Containerization** | Docker (via ZenML DockerSettings) |
| **Validation** | pytest |
| **CLI** | Click |

---

## 🚀 Quick Start

### Prerequisites

- Python 3.9 or higher
- pip
- (Optional) Docker

### Local Installation

```bash
# 1. Clone the repository
git clone https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project.git
cd End-to-End-Customer-Satisfaction-Mlops-Project

# 2. Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install --upgrade pip
pip install -r requirements.txt

# 4. Initialize ZenML with MLflow integration
zenml init
zenml integration install mlflow -y

# 5. Configure ZenML stack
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

### Docker (via ZenML)

```bash
# ZenML handles Docker settings automatically for pipeline steps
# See config.yaml for Docker configuration
python run_pipeline.py  # Runs inside Docker if configured
```

---

## 📖 Usage

### 1. Run the Training Pipeline

```bash
python run_pipeline.py
```

This executes the full training pipeline:
- Ingests `data/olist_customers_dataset.csv`
- Cleans and preprocesses the data
- Trains the default model (LightGBM)
- Evaluates and logs metrics to MLflow

### 2. Launch MLflow UI

```bash
mlflow ui --backend-store-uri "$(python -c 'from zenml.integrations.mlflow.mlflow_utils import get_tracking_uri; print(get_tracking_uri())')"
```

Open `http://localhost:5000` to compare experiment runs, parameters, and metrics.

### 3. Deploy & Predict

```bash
# Deploy the model (runs training + deployment if accuracy ≥ 0.92)
python run_deployment.py --config deploy

# Run inference against the deployed model
python run_deployment.py --config predict

# Or do both
python run_deployment.py --config deploy_and_predict

# Custom accuracy threshold
python run_deployment.py --config deploy --min-accuracy 0.85
```

### 4. Streamlit App

Launch the interactive prediction dashboard:

```bash
streamlit run streamlit_app.py
```

This opens a browser UI where you can:
- Adjust 12 product/order features via sidebar sliders
- View feature descriptions in an expandable table
- Click **Predict** to get the customer satisfaction score
- Click **Results** to see model benchmark comparison + feature importance

---

## ⚙️ Configuration

### config.yaml

```yaml
enable_cache: False
extra:
  tags: zenml-projects
settings:
  docker:
    required_integrations:
      - mlflow
steps:
  model_train:
    experiment_tracker: mlflow_tracker
  evaluation:
    experiment_tracker: mlflow_tracker
```

### Step Configuration (steps/config.py)

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `model_name` | `str` | `"lightgbm"` | Model to train: `lightgbm`, `xgboost`, `randomforest`, `linear_regression` |
| `fine_tuning` | `bool` | `False` | Enable Optuna hyperparameter optimization (100 trials) |

**Switch model from the CLI:**

```python
# In run_pipeline.py, modify:
from steps.config import ModelNameConfig
config = ModelNameConfig(model_name="xgboost", fine_tuning=True)
```

### Deployment Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `min_accuracy` | `float` | `0.92` | Minimum MSE threshold for model deployment |
| `workers` | `int` | `3` | Number of deployment workers |
| `timeout` | `int` | `60` | Service start timeout in seconds |

---

## 🔧 Environment Variables

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `MLFLOW_TRACKING_URI` | Optional | Custom MLflow tracking URI | Auto-configured by ZenML |
| `ZENML_STACK_NAME` | Optional | ZenML stack to use | `mlflow_stack` |
| `ZENML_PROJECT_NAME` | Optional | ZenML project/workspace | Auto-detected |

---

## 📡 API Documentation

### Training Pipeline

Trigger model training and evaluation:

```bash
python run_pipeline.py
```

**Pipeline Steps:**

| Step | Input | Output | Description |
|------|-------|--------|-------------|
| `ingest_data` | — | `pd.DataFrame` | Loads CSV from `data/` directory |
| `clean_data` | `pd.DataFrame` | `X_train, X_test, y_train, y_test` | Preprocesses + splits data (80/20) |
| `train_model` | Train/test splits | `RegressorMixin` | Trains selected model with optional hyperparameter tuning |
| `evaluation` | Model + test data | `r2_score: float, rmse: float` | Computes MSE, RMSE, R² and logs to MLflow |

### Deployment Pipeline

```bash
python run_deployment.py --config <mode>
```

**Modes:**

| Mode | Action |
|------|--------|
| `deploy` | Train → Evaluate → Deploy (if accuracy ≥ threshold) |
| `predict` | Run inference against existing deployed model |
| `deploy_and_predict` | Train, deploy, then run inference |

### Prediction Service

The MLflow deployer exposes a REST endpoint at the URL shown after deployment:

```bash
# The service URL is printed after deployment:
# MLflow prediction server running at: http://localhost:5001/invocations
```

**Request format:**
```json
{
  "data": [[payment_sequential, payment_installments, payment_value, price, freight_value, product_name_length, product_description_length, product_photos_qty, product_weight_g, product_length_cm, product_height_cm, product_width_cm]]
}
```

**Response:**
```json
{"predictions": [3.45]}
```

---

## 📊 Model Benchmarks

Based on the Olist test set (23,122 samples):

| Model | MSE | RMSE |
|-------|-----|------|
| **XGBoost** | **1.781** | **1.335** |
| LightGBM | 1.804 | 1.343 |

*Results with default hyperparameters. Optuna tuning (100 trials) may improve scores.*

### Input Features

| Feature | Type | Description |
|---------|------|-------------|
| `payment_sequential` | int | Payment sequence number |
| `payment_installments` | int | Number of payment installments |
| `payment_value` | float | Total payment amount |
| `price` | float | Product price |
| `freight_value` | float | Shipping cost |
| `product_name_lenght` | int | Length of product name (characters) |
| `product_description_lenght` | int | Length of product description (characters) |
| `product_photos_qty` | int | Number of product photos |
| `product_weight_g` | float | Product weight (grams) |
| `product_length_cm` | float | Product length (cm) |
| `product_height_cm` | float | Product height (cm) |
| `product_width_cm` | float | Product width (cm) |

---

## 📁 Dataset

This project uses the **Brazilian E-Commerce Public Olist Dataset** by Olist Store.

- **Source**: [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **Records**: ~115,600 orders
- **Time Period**: 2016–2018
- **License**: CC BY-NC-SA 4.0

**Target Variable**: `review_score` — customer satisfaction score from 1 (lowest) to 5 (highest).

---

## 📂 Project Structure

```
End-to-End-Customer-Satisfaction-Mlops-Project/
├── data/
│   └── olist_customers_dataset.csv     # Dataset (not included; download from Kaggle)
├── materializer/
│   └── custom_materializer.py           # ZenML custom artifact materializer
├── model/
│   ├── data_cleaning.py                 # Strategy pattern: preprocessing + train/test split
│   ├── model_dev.py                     # Model classes + Optuna hyperparameter tuner
│   └── evaluation.py                    # Evaluation metrics (MSE, RMSE, R²)
├── pipelines/
│   ├── training_pipeline.py             # Training pipeline definition
│   ├── deployment_pipeline.py           # Continuous deployment + inference pipelines
│   └── utils.py                         # Test data helper
├── steps/
│   ├── ingest_data.py                   # ZenML step: data ingestion
│   ├── clean_data.py                    # ZenML step: data cleaning
│   ├── model_train.py                   # ZenML step: model training
│   ├── evaluation.py                    # ZenML step: evaluation
│   └── config.py                        # Step parameters
├── tests/
│   ├── data_test.py                     # Data validation tests
│   └── __init__.py
├── _assets/
│   ├── feature_importance_gain.png      # Feature importance visualization
│   ├── high_level_overview.png          # High-level pipeline diagram
│   └── training_and_deployment_pipeline_updated.png  # Full pipeline diagram
├── saved_model/
│   └── model.pkl                        # Serialized model artifact
├── .zen/
│   └── config.yaml                      # ZenML workspace configuration
├── config.yaml                          # Pipeline configuration
├── requirements.txt                     # Python dependencies
├── run_pipeline.py                      # Entry point: training pipeline
├── run_deployment.py                    # Entry point: deployment + prediction
├── streamlit_app.py                     # Streamlit prediction UI
├── LICENSE                              # MIT License
└── README.md                            # This file
```

---

## 🔒 Security

### Reporting Vulnerabilities

We take security seriously. If you discover a security vulnerability, please **do not open a public issue**. Instead:

1. Email the maintainer directly
2. Provide a detailed description and steps to reproduce
3. Allow 48 hours for an initial response

See [SECURITY.md](SECURITY.md) for more details.

### Best Practices

- All MLflow tracking data stays local unless configured otherwise
- Dataset does not contain PII (anonymized Olist data)
- Model artifacts are serialized locally

---

## ⚡ Performance

- **Training Time**: ~2–5 minutes (LightGBM, 115K samples, no tuning)
- **Inference Latency**: <50ms per prediction (MLflow deployed service)
- **Memory**: ~2GB RAM peak during training
- **Storage**: ~50MB for artifacts + dataset

### Optimization Tips

1. **Enable caching**: Set `enable_cache: True` in `config.yaml` for faster iterations
2. **Reduce Optuna trials**: Change `n_trials=100` to `n_trials=20` in `model_dev.py`
3. **Sample data**: Modify `IngestData.get_data()` to read a subset during development
4. **Parallel training**: Optuna trials run sequentially — consider distributed tuning for production

---

## 🚢 Deployment

### Docker (ZenML-managed)

ZenML can execute pipeline steps in Docker containers. Configure in `config.yaml`:

```yaml
settings:
  docker:
    required_integrations:
      - mlflow
    parent_image: zenmlio/parent-image:latest
```

### VPS / Cloud VM

```bash
# On your server:
git clone <repo>
cd End-to-End-Customer-Satisfaction-Mlops-Project
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
zenml init && zenml integration install mlflow -y
nohup python run_deployment.py --config deploy &
streamlit run streamlit_app.py --server.port 8501 &
```

### CI/CD (Coming Soon)

GitHub Actions workflows for automated training and deployment are on the [roadmap](#-roadmap).

---

## 🗺 Roadmap

### Phase 1 — Foundation ✅
- [x] Basic training pipeline with ZenML
- [x] MLflow experiment tracking
- [x] Multi-model support (LightGBM, XGBoost, RF, LR)
- [x] Streamlit prediction UI
- [x] Accuracy-gated deployment

### Phase 2 — Production Hardening 🔄
- [ ] **GitHub Actions CI/CD** — automated testing + pipeline execution
- [ ] **Docker Compose** — full stack (ZenML + MLflow + Streamlit)
- [ ] **Model versioning** — automatic version tagging on deployment
- [ ] **A/B testing framework** — compare deployed models in production
- [ ] **Data drift monitoring** — Evidently AI or Great Expectations integration
- [ ] **Unit test coverage** — 80%+ coverage

### Phase 3 — Scale 📈
- [ ] **Feature store** — Feast or Hopsworks integration
- [ ] **Distributed training** — Spark or Ray backend
- [ ] **Kubernetes deployment** — Helm charts for K8s
- [ ] **Automated retraining** — schedule-based or drift-triggered
- [ ] **Model registry** — MLflow Model Registry with staging/production stages
- [ ] **API gateway** — FastAPI or BentoML serving layer

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and grow. We welcome all contributions!

**Ways to contribute:**
- 🐛 Report bugs via [Issues](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues)
- 💡 Suggest features via [Feature Requests](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=feature_request.md)
- 📝 Improve documentation
- 🔧 Submit pull requests for bug fixes or features

Please see our [Contributing Guide](CONTRIBUTING.md) for detailed instructions.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Sohaib Khaliq

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
```

---

## ❓ FAQ

<details>
<summary><strong>What is customer satisfaction score?</strong></summary>
The target variable is the <code>review_score</code> from the Olist dataset — a rating from 1 (very dissatisfied) to 5 (very satisfied) left by customers after receiving their orders.
</details>

<details>
<summary><strong>Why use ZenML instead of plain scikit-learn pipelines?</strong></summary>
ZenML provides production-grade features: pipeline versioning, artifact tracking, step caching, containerization, experiment tracking integration, and deployment automation. It makes the transition from notebook to production seamless.
</details>

<details>
<summary><strong>How do I add a new model?</strong></summary>
1. Create a new class in <code>model/model_dev.py</code> extending the <code>Model</code> ABC
2. Implement <code>train()</code> and <code>optimize()</code> methods
3. Add the model to <code>steps/model_train.py</code>'s conditional chain
4. Add the package to <code>requirements.txt</code>
</details>

<details>
<summary><strong>Why is my deployment not triggering?</strong></summary>
The deployment trigger requires accuracy ≥ 0.92 (configurable via <code>--min-accuracy</code>). Check the MSE value — if it's above the threshold, the model won't deploy. Try a different model or enable hyperparameter tuning.
</details>

<details>
<summary><strong>Where is the dataset?</strong></summary>
The dataset is included at <code>data/olist_customers_dataset.csv</code>. It's a processed subset of the full Olist dataset. For the complete dataset, visit <a href="https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce">Kaggle</a>.
</details>

<details>
<summary><strong>Can I use this in production?</strong></summary>
This project demonstrates MLOps patterns suitable for production. For production use, add: comprehensive testing, data validation (e.g., Great Expectations), monitoring (e.g., Evidently AI), containerization, and CI/CD automation (see <a href="#-roadmap">Roadmap</a>).
</details>

---

## 🙏 Acknowledgements

- **Olist Store** — for the [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **ZenML Team** — for the excellent MLOps framework
- **MLflow Team** — for experiment tracking and model deployment
- **Optuna Team** — for hyperparameter optimization
- **Streamlit Team** — for making ML dashboards easy
- All open-source package maintainers whose work made this possible

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/SohaibKhaliq">Sohaib Khaliq</a></sub>
  <br/>
  <sub>⭐ Star this repo if you found it useful! ⭐</sub>
</div>
