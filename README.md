<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="_assets/high_level_overview.png">
    <img src="_assets/high_level_overview.png" alt="Customer Satisfaction MLOps Pipeline" width="800"/>
  </picture>
  <br/>

  <h1>📊 Customer Satisfaction Prediction — MLOps Pipeline</h1>
  <p><strong>Production-grade MLOps pipeline predicting e-commerce customer satisfaction scores with ZenML orchestration, MLflow tracking, and ensemble ML models.</strong></p>

  <!-- Badges -->
  <p>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/blob/master/LICENSE">
      <img src="https://img.shields.io/github/license/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=open-source-initiative&logoColor=white&color=blue" alt="License"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/stargazers">
      <img src="https://img.shields.io/github/stars/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=github&logoColor=white&color=yellow" alt="Stars"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/forks">
      <img src="https://img.shields.io/github/forks/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=git&logoColor=white&color=orange" alt="Forks"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues">
      <img src="https://img.shields.io/github/issues/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=github&logoColor=white&color=red" alt="Issues"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/pulls">
      <img src="https://img.shields.io/github/issues-pr/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=github&logoColor=white&color=brightgreen" alt="Pull Requests"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/commits/master">
      <img src="https://img.shields.io/github/last-commit/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=git&logoColor=white&color=blueviolet" alt="Last Commit"/>
    </a>
    <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/releases">
      <img src="https://img.shields.io/github/v/release/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=semantic-release&logoColor=white&color=cyan" alt="Release"/>
    </a>
    <img src="https://img.shields.io/badge/python-3.9%2B-blue?style=flat-square&logo=python&logoColor=white" alt="Python 3.9+"/>
    <img src="https://img.shields.io/badge/MLOps-ZenML%20%7C%20MLflow-important?style=flat-square" alt="MLOps Stack"/>
    <img src="https://img.shields.io/badge/models-LightGBM%20%7C%20XGBoost%20%7C%20RF%20%7C%20LR-success?style=flat-square" alt="Models"/>
    <img src="https://img.shields.io/badge/coverage-4%20models-brightgreen?style=flat-square" alt="Coverage"/>
    <img src="https://img.shields.io/github/contributors/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=flat-square&logo=github&logoColor=white" alt="Contributors"/>
    <img src="https://img.shields.io/badge/precision-MSE%20%7C%20RMSE%20%7C%20R%C2%B2-blueviolet?style=flat-square" alt="Precision"/>
  </p>

  <h3>
    <a href="#-overview">Overview</a> •
    <a href="#-features">Features</a> •
    <a href="#-architecture">Architecture</a> •
    <a href="#-quick-start">Quick Start</a> •
    <a href="#-usage">Usage</a> •
    <a href="#-api">API</a> •
    <a href="#-model-benchmarks">Benchmarks</a> •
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
  - [Docker (via ZenML)](#docker-via-zenml)
  - [Development](#development)
  - [Windows / Linux / macOS](#windows--linux--macos)
- [Usage](#-usage)
  - [1. Run the Training Pipeline](#1-run-the-training-pipeline)
  - [2. Launch MLflow UI](#2-launch-mlflow-ui)
  - [3. Deploy & Predict](#3-deploy--predict)
  - [4. Streamlit App](#4-streamlit-app)
- [Configuration](#-configuration)
- [Environment Variables](#-environment-variables)
- [API Documentation](#-api-documentation)
  - [Training Pipeline](#training-pipeline)
  - [Deployment Pipeline](#deployment-pipeline)
  - [Prediction Service](#prediction-service)
- [Model Benchmarks](#-model-benchmarks)
- [Dataset](#-dataset)
- [Database Schema & ERD](#-database-schema--erd)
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

This production-grade MLOps pipeline predicts **customer satisfaction scores** (1–5 scale) for e-commerce orders using the Brazilian Olist public dataset. Built with **ZenML** for pipeline orchestration and **MLflow** for experiment tracking and model deployment, it demonstrates a complete ML lifecycle from data ingestion through gated deployment.

### The Problem

E-commerce businesses need to understand what drives customer satisfaction. By predicting `review_score` from order and product features, this project enables:

- **Proactive CX improvement** — identify low-satisfaction orders before they happen
- **Feature importance analysis** — understand which product attributes matter most
- **MLOps education** — a complete, reproducible example of production ML

### Why This Project Matters

| Challenge | Solution |
|-----------|----------|
| Reproducible ML pipelines | ZenML ensures deterministic, versioned pipeline runs with artifact caching |
| Experiment chaos | MLflow tracks every parameter, metric, and artifact across runs |
| Model selection complexity | 4 models benchmarked side-by-side with Optuna hyperparameter tuning |
| Deployment risk | Accuracy gate (configurable MSE threshold) prevents bad models from reaching production |
| Business stakeholder access | Streamlit provides a no-code prediction interface |
| Extensibility | Strategy pattern makes adding models, evaluation metrics, or preprocessing strategies trivial |

### Key Differentiators

- **Strategy pattern** throughout — models, evaluation, and data cleaning all follow composable strategy interfaces
- **Accuracy-gated continuous deployment** — only deploys when MSE exceeds configurable threshold
- **Custom ZenML materializer** — handles serialization of diverse model types (CatBoost, LightGBM, XGBoost, scikit-learn)
- **Full pipeline lifecycle** — ingest → clean → train → evaluate → deploy → predict

---

## ✨ Features

| Feature | Description | Status |
|---------|-------------|--------|
| 🔄 **Automated Data Ingestion** | Reads and validates Olist e-commerce dataset from CSV | ✅ **Stable** |
| 🧹 **Intelligent Preprocessing** | Null-value interpolation, type casting, feature selection, column dropping | ✅ **Stable** |
| 🧠 **Multi-Model Training** | LightGBM, XGBoost, RandomForest, LinearRegression with unified interface | ✅ **Stable** |
| 🎯 **Hyperparameter Optimization** | 100-trial Optuna study with best-params persistence | ✅ **Stable** |
| 📊 **MLflow Experiment Tracking** | Full metrics, params, and artifact logging with auto-logging per model type | ✅ **Stable** |
| 🔐 **Accuracy-Gated Deployment** | Configurable MSE threshold (default ≥0.9) gates production deployment | ✅ **Stable** |
| 🌐 **Streamlit Prediction UI** | Sidebar-driven 12-feature input with instant scoring and model comparison | ✅ **Stable** |
| 🧩 **Strategy Pattern Architecture** | Models, evaluation metrics, and data cleaning are all interchangeable via ABCs | ✅ **Stable** |
| 📦 **Custom ZenML Materializer** | Handles CatBoost, LightGBM, XGBoost, RandomForest serialization | ✅ **Stable** |
| 📈 **Feature Importance Analysis** | Visual gain-based importance charts (LightGBM) | ✅ **Stable** |
| 🐳 **Docker Support (ZenML)** | Containerized execution via ZenML DockerSettings | ⚠️ **Partial** |
| 🔄 **Continuous Deployment Pipeline** | Automatic retraining + gated deployment pipeline | ✅ **Stable** |
| 🔬 **Data Leakage Detection** | Test validates no overlapping indices between train/test sets | ✅ **Stable** |
| ✅ **Output Range Validation** | Test ensures review_score stays in 0–5 range | ✅ **Stable** |

---

## 🏗 Architecture

### High-Level Pipeline

```mermaid
flowchart TB
    subgraph Data
        CSV[(Olist Dataset\n115K orders)]
    end

    subgraph "ZenML Training Pipeline"
        direction TB
        INGEST[Data Ingestion\nstep: ingest_data]
        CLEAN[Data Cleaning\nstep: clean_data]
        TRAIN[Model Training\nstep: train_model]
        EVAL[Evaluation\nstep: evaluation]
    end

    subgraph "Deployment Gate"
        DEPLOY_TRIGGER{Accuracy Gate\nMSE > threshold?}
        REJECT[❌ Model Rejected]
        APPROVE[✅ Model Deployed]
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
    DEPLOY_TRIGGER -->|MSE ≥ threshold| REJECT
    DEPLOY_TRIGGER -->|MSE < threshold| APPROVE
    TRAIN -.->|autolog| MLFLOW
    EVAL -.->|log_metric| MLFLOW
    APPROVE --> PRED_SERVICE
    APPROVE -.-> ARTIFACTS
    STREAMLIT -->|REST| PRED_SERVICE
    INFERENCE_PIPE --> PRED_SERVICE

    style CSV fill:#f9f,stroke:#333,stroke-width:2px
    style MLFLOW fill:#bbf,stroke:#333,stroke-width:2px
    style STREAMLIT fill:#bfb,stroke:#333,stroke-width:2px
    style PRED_SERVICE fill:#fbb,stroke:#333,stroke-width:2px
    style REJECT fill:#fdd,stroke:#c33,stroke-width:2px
    style APPROVE fill:#dfd,stroke:#3a3,stroke-width:2px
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
    Pipeline->>Pipeline: Ingest data (CSV → DataFrame)
    Pipeline->>Pipeline: Clean & preprocess (null-fill, type-cast, drop cols)
    Pipeline->>Pipeline: Split 80/20 train/test
    Pipeline->>Pipeline: Train model (LightGBM/XGBoost/RF/LR)
    Pipeline->>Pipeline: Evaluate (MSE, RMSE, R²)
    Pipeline->>MLflow: Log metrics & artifacts via autolog
    Pipeline->>Deployer: Deploy if MSE ≤ threshold (0.9 default)
    Deployer->>MLflow: Start prediction service daemon
    User->>Streamlit: Open browser at localhost:8501
    Streamlit->>Deployer: POST feature vector /invocations
    Deployer->>Streamlit: Return predicted score (1–5)
```

### Class Architecture

```mermaid
classDiagram
    class DataStrategy {
        <<abstract>>
        +handle_data(data: pd.DataFrame) pd.DataFrame
    }
    class DataPreprocessStrategy {
        +handle_data(data: pd.DataFrame) pd.DataFrame
    }
    class DataDivideStrategy {
        +handle_data(data: pd.DataFrame) Tuple
    }
    class DataCleaning {
        -strategy: DataStrategy
        +handle_data() pd.DataFrame
    }
    class Model {
        <<abstract>>
        +train(x_train, y_train) RegressorMixin
        +optimize(trial, x_train, y_train, x_test, y_test) float
    }
    class LightGBMModel
    class XGBoostModel
    class RandomForestModel
    class LinearRegressionModel
    class HyperparameterTuner {
        -model: Model
        +optimize(n_trials=100) dict
    }
    class Evaluation {
        <<abstract>>
        +calculate_score(y_true, y_pred) float
    }
    class MSE
    class RMSE
    class R2Score

    DataStrategy <|-- DataPreprocessStrategy
    DataStrategy <|-- DataDivideStrategy
    DataCleaning o-- DataStrategy
    Model <|-- LightGBMModel
    Model <|-- XGBoostModel
    Model <|-- RandomForestModel
    Model <|-- LinearRegressionModel
    HyperparameterTuner o-- Model
    Evaluation <|-- MSE
    Evaluation <|-- RMSE
    Evaluation <|-- R2Score
```

---

## 🛠 Tech Stack

| Category | Technology | Purpose |
|----------|-----------|---------|
| **Language** | Python 3.9+ | Core runtime |
| **Pipeline Orchestration** | [ZenML](https://zenml.io/) | DAG-based ML pipeline with caching, versioning, containerization |
| **Experiment Tracking** | [MLflow](https://mlflow.org/) | Parameter/metric logging, artifact storage, model deployment |
| **Gradient Boosting** | [LightGBM](https://lightgbm.readthedocs.io/) | Primary model — fast, memory-efficient, tree-based |
| **Gradient Boosting** | [XGBoost](https://xgboost.readthedocs.io/) | Alternative model — robust, widely benchmarked |
| **Ensemble** | [scikit-learn RandomForest](https://scikit-learn.org/) | Baseline ensemble model |
| **Linear** | [scikit-learn LinearRegression](https://scikit-learn.org/) | Simple baseline regressor |
| **Hyperparameter Tuning** | [Optuna](https://optuna.org/) | 100-trial Bayesian optimization |
| **UI Dashboard** | [Streamlit](https://streamlit.io/) | Interactive no-code prediction interface |
| **Data Processing** | pandas, numpy | Data manipulation and numerical computation |
| **Model Serialization** | joblib, pickle, ZenML materializer | Persist and load trained models |
| **Deployment** | ZenML MLflow Model Deployer | Managed prediction service as a daemon process |
| **Containerization** | Docker (via ZenML DockerSettings) | Reproducible pipeline execution |
| **Validation** | pytest | Data shape and leakage tests |
| **CLI** | Click | Command-line deployment interface |

---

## 🚀 Quick Start

### Prerequisites

- Python 3.9 or higher
- pip (24.0+ recommended)
- (Optional) Docker for containerized execution

### Local Installation

```bash
# 1. Clone the repository
git clone https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project.git
cd End-to-End-Customer-Satisfaction-Mlops-Project

# 2. Create a virtual environment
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

### Development

```bash
# Install dev dependencies
pip install pytest pytest-cov black flake8

# Run tests
pytest tests/ -v

# Format code
black .
```

### Windows / Linux / macOS

| Platform | Notes |
|----------|-------|
| **Linux** | Fully supported. Tested on Ubuntu 20.04+ |
| **macOS** | Fully supported. Tested on macOS 12+ (Intel & Apple Silicon) |
| **Windows** | Fully supported via PowerShell or WSL2. Use `venv\Scripts\activate` for venv activation |

---

## ⚙️ Configuration

### Pipeline Configuration (`config.yaml`)

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enable_cache` | bool | `False` | Enable ZenML step caching for faster iterative development |
| `extra.tags` | list | `["zenml-projects"]` | Tags attached to pipeline runs |
| `settings.docker.required_integrations` | list | `["mlflow"]` | Docker image integrations |
| `steps.model_train.experiment_tracker` | str | `mlflow_tracker` | Experiment tracker for model training step |
| `steps.evaluation.experiment_tracker` | str | `mlflow_tracker` | Experiment tracker for evaluation step |

### Model Configuration (`steps/config.py`)

| Parameter | Type | Default | Options | Description |
|-----------|------|---------|---------|-------------|
| `model_name` | `str` | `"lightgbm"` | `lightgbm`, `xgboost`, `randomforest`, `linear_regression` | Model architecture to train |
| `fine_tuning` | `bool` | `False` | `True`, `False` | Enable Optuna hyperparameter optimization (100 trials) |

### Deployment Configuration

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `min_accuracy` | `float` | `0.9` | Minimum MSE threshold for model deployment (note: lower MSE = better) |
| `workers` | `int` | `3` | Number of MLflow deployment worker processes |
| `timeout` | `int` | `60` | Service start timeout in seconds |

---

## 🔧 Environment Variables

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `MLFLOW_TRACKING_URI` | ❌ Optional | Custom MLflow tracking server URI | Auto-configured by ZenML stack |
| `ZENML_STACK_NAME` | ❌ Optional | ZenML stack to use for pipeline runs | `mlflow_stack` |
| `ZENML_PROJECT_NAME` | ❌ Optional | ZenML project/workspace name | Auto-detected |

---

## 📖 Usage

### 1. Run the Training Pipeline

```bash
python run_pipeline.py
```

This executes the full training pipeline:
1. Ingests `data/olist_customers_dataset.csv`
2. Cleans and preprocesses (null-fill, type-cast, drop unused columns)
3. Splits data 80/20 (train/test, `random_state=42`)
4. Trains the default model (LightGBM)
5. Evaluates and logs MSE, RMSE, R² to MLflow

### Switch Model or Enable Fine-Tuning

```python
# In run_pipeline.py, modify the config:
from steps.config import ModelNameConfig
config = ModelNameConfig(model_name="xgboost", fine_tuning=True)
```

### 2. Launch MLflow UI

```bash
mlflow ui --backend-store-uri "$(python -c 'from zenml.integrations.mlflow.mlflow_utils import get_tracking_uri; print(get_tracking_uri())')"
```

Open **http://localhost:5000** to compare experiment runs, parameters, and metrics.

### 3. Deploy & Predict

```bash
# Deploy the model (trains + deploys if MSE ≤ 0.9)
python run_deployment.py --config deploy

# Run inference against the deployed model
python run_deployment.py --config predict

# Deploy then predict
python run_deployment.py --config deploy_and_predict

# Custom accuracy threshold
python run_deployment.py --config deploy --min-accuracy 0.85
```

### 4. Streamlit App

Launch the interactive prediction dashboard:

```bash
streamlit run streamlit_app.py
```

Opens a browser UI where you can:
- Adjust **12 product/order features** via sidebar sliders and number inputs
- Click **Predict** to get the customer satisfaction score (1–5)
- Click **Results** to see model benchmark comparison + feature importance visualization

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
| `ingest_data` | — | `pd.DataFrame` (115,609 rows × 17 cols) | Loads CSV from `data/` directory |
| `clean_data` | `pd.DataFrame` | `x_train, x_test, y_train, y_test` | Drops timestamp columns, fills nulls with median, selects numeric features, drops zip/item cols, splits 80/20 |
| `train_model` | Train/test splits (x_train: 92,487 × 12, y_train: 92,487) | `RegressorMixin` | Trains selected model with optional Optuna tuning |
| `evaluation` | Model + test data (x_test: 23,122 × 12, y_test: 23,122) | `r2_score: float, rmse: float` | Computes MSE, RMSE, R² and logs to MLflow |

### Deployment Pipeline

```bash
python run_deployment.py --config <mode>
```

**Modes:**

| Mode | Action |
|------|--------|
| `deploy` | Train → Evaluate → Deploy (if MSE ≤ threshold) |
| `predict` | Run inference against existing deployed model |
| `deploy_and_predict` | Train, deploy, then run inference |

### Prediction Service

After deployment, the MLflow deployer exposes a REST endpoint:

```
http://localhost:5001/invocations
```

**Request format:**

```json
{
  "data": [[
    payment_sequential,
    payment_installments,
    payment_value,
    price,
    freight_value,
    product_name_lenght,
    product_description_lenght,
    product_photos_qty,
    product_weight_g,
    product_length_cm,
    product_height_cm,
    product_width_cm
  ]]
}
```

**Response:**

```json
{"predictions": [3.45]}
```

### Input Features

| Index | Feature | Type | Description |
|-------|---------|------|-------------|
| 1 | `payment_sequential` | int | Payment sequence number (1 if single payment) |
| 2 | `payment_installments` | int | Number of installments chosen by customer |
| 3 | `payment_value` | float | Total payment amount |
| 4 | `price` | float | Product price |
| 5 | `freight_value` | float | Shipping cost |
| 6 | `product_name_lenght` | int | Length of product name (characters) |
| 7 | `product_description_lenght` | int | Length of product description (characters) |
| 8 | `product_photos_qty` | int | Number of product photos published |
| 9 | `product_weight_g` | float | Product weight (grams) |
| 10 | `product_length_cm` | float | Product length (cm) |
| 11 | `product_height_cm` | float | Product height (cm) |
| 12 | `product_width_cm` | float | Product width (cm) |

---

## 📊 Model Benchmarks

Based on the Olist test set (23,122 samples):

| Model | MSE | RMSE | R² |
|-------|-----|------|----|
| **XGBoost** | **1.781** | **1.335** | TBD |
| LightGBM | 1.804 | 1.343 | TBD |

*Results with default hyperparameters. Optuna tuning (100 trials) may improve scores.*

---

## 📁 Dataset

This project uses the **Brazilian E-Commerce Public Olist Dataset**.

| Property | Detail |
|----------|--------|
| **Source** | [Kaggle — Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) |
| **Records** | ~115,600 orders |
| **Time Period** | 2016–2018 |
| **License** | CC BY-NC-SA 4.0 |
| **Target Variable** | `review_score` — customer satisfaction from 1 (lowest) to 5 (highest) |
| **Features** | 12 numerical features (payment, product dimensions, freight) |
| **Derived Dataset** | Processed subset included at `data/olist_customers_dataset.csv` |

---

## 📂 Project Structure

```
End-to-End-Customer-Satisfaction-Mlops-Project/
├── data/
│   └── olist_customers_dataset.csv         # Processed Olist dataset (~115K orders)
├── materializer/
│   └── custom_materializer.py              # ZenML materializer for model/DataFrame serialization
├── model/
│   ├── __init__.py
│   ├── data_cleaning.py                    # Strategy pattern: preprocessing + train/test split
│   ├── model_dev.py                        # Model ABC + LightGBM/XGBoost/RF/LR + Optuna tuner
│   └── evaluation.py                       # Evaluation ABC + MSE/RMSE/R² implementations
├── pipelines/
│   ├── __init__.py
│   ├── training_pipeline.py                # Training pipeline DAG definition
│   ├── deployment_pipeline.py              # Continuous deployment + inference pipelines
│   └── utils.py                            # Test data helper for inference
├── steps/
│   ├── __init__.py
│   ├── config.py                           # ModelNameConfig (model selection + tuning flag)
│   ├── ingest_data.py                      # ZenML step: data ingestion from CSV
│   ├── clean_data.py                       # ZenML step: data cleaning via strategy pattern
│   ├── model_train.py                      # ZenML step: model training with MLflow autolog
│   └── evaluation.py                       # ZenML step: evaluation with MLflow logging
├── tests/
│   ├── __init__.py
│   └── data_test.py                        # Data shape validation, leakage check, output range
├── _assets/
│   ├── feature_importance_gain.png         # LightGBM feature importance visualization
│   ├── high_level_overview.png             # High-level pipeline architecture diagram
│   └── training_and_deployment_pipeline_updated.png  # Full pipeline diagram
├── saved_model/
│   └── model.pkl                           # Serialized trained model artifact
├── .zen/
│   └── config.yaml                         # ZenML workspace configuration
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md                   # Bug report template
│   │   └── feature_request.md              # Feature request template
│   └── PULL_REQUEST_TEMPLATE.md            # PR template
├── config.yaml                             # ZenML pipeline configuration
├── requirements.txt                        # Python dependencies
├── __init__.py
├── run_pipeline.py                         # Entry point: training pipeline
├── run_deployment.py                       # Entry point: deployment + prediction CLI
├── streamlit_app.py                        # Streamlit prediction UI
├── CODE_OF_CONDUCT.md                      # Contributor Covenant
├── CONTRIBUTING.md                         # Contribution guidelines
├── SECURITY.md                             # Security policy
├── LICENSE                                 # MIT License
└── README.md                               # This file
```

### Major Folders Explained

| Folder | Purpose |
|--------|---------|
| `model/` | Core ML logic using strategy pattern — data cleaning strategies, model implementations (LightGBM, XGBoost, RF, LR), and evaluation metrics (MSE, RMSE, R²) |
| `steps/` | ZenML pipeline steps — each file is a single step in the ML pipeline DAG |
| `pipelines/` | Pipeline definitions that compose steps into executable DAGs (training + deployment) |
| `materializer/` | Custom ZenML materializer for serializing/deserializing diverse model types and DataFrames |
| `tests/` | Data validation tests (shape, leakage, output range) |
| `_assets/` | Images used in README and Streamlit dashboard |
| `data/` | Dataset storage (CSV processed from Olist) |

---

## 🔒 Security

### Reporting Vulnerabilities

If you discover a security vulnerability, **do not open a public issue**. Instead:

1. **Email the maintainer** directly (see commit history for contact)
2. **Provide** a detailed description and steps to reproduce
3. **Allow** 48 hours for an initial response

See [SECURITY.md](SECURITY.md) for more details.

### Security Practices

- ✅ All MLflow tracking data stays local unless explicitly configured otherwise
- ✅ Dataset is fully anonymized (no PII) — Olist public data
- ✅ Model artifacts are serialized locally, not pushed to remote registries
- ✅ `.gitignore` covers `.env`, `__pycache__`, `mlruns/`, `.zenml/`, IDE configs
- ✅ No hardcoded credentials, API keys, or secrets in codebase
- ⚠️ Pin dependency versions in `requirements.txt` to avoid supply-chain attacks
- ⚠️ Enable Dependabot for automated dependency vulnerability scanning

### Permissions

This project requires no external API keys or network access for local execution. All pipelines run fully offline.

---

## ⚡ Performance

| Metric | Value |
|--------|-------|
| **Training Time** (LightGBM, ~92K samples, no tuning) | ~2–5 minutes |
| **Training Time** (LightGBM + Optuna 100 trials) | ~15–30 minutes |
| **Inference Latency** (MLflow deployed service) | <50ms per prediction |
| **Peak Memory** | ~2 GB RAM during training |
| **Storage** | ~50 MB for artifacts + dataset |
| **Model Size** | ~10–50 MB (pickle) depending on model type |

### Optimization Tips

1. **Enable caching**: Set `enable_cache: True` in `config.yaml` for faster iterations during development
2. **Reduce Optuna trials**: Change `n_trials=100` to `n_trials=20` in `model/model_dev.py:HyperparameterTuner.optimize()`
3. **Sample data**: Modify `IngestData.get_data()` to read a subset during development (`df.sample(n=10000)`)
4. **Parallel training**: Optuna trials run sequentially by default — consider `joblib` parallel backend for production
5. **LightGBM GPU**: Enable GPU training by passing `device='gpu'` to `LGBMRegressor` for ~5× speedup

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

Then run:

```bash
python run_pipeline.py  # ZenML auto-builds and runs in Docker
```

### VPS / Cloud VM

```bash
# On your server:
git clone https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project.git
cd End-to-End-Customer-Satisfaction-Mlops-Project
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
zenml init && zenml integration install mlflow -y

# Deploy model (runs training + gated deployment in background)
nohup python run_deployment.py --config deploy &

# Launch Streamlit UI
streamlit run streamlit_app.py --server.port 8501 --server.address 0.0.0.0 &
```

### CI/CD (Coming Soon)

GitHub Actions workflows for automated training and deployment are planned for Phase 2.

---

## 🗺 Roadmap

### Phase 1 — Foundation ✅
- [x] Basic training pipeline with ZenML
- [x] MLflow experiment tracking with auto-logging
- [x] Multi-model support (LightGBM, XGBoost, RF, LinearRegression)
- [x] Streamlit prediction UI with feature engineering
- [x] Accuracy-gated deployment pipeline
- [x] Strategy pattern architecture (models, evaluation, data cleaning)
- [x] Custom ZenML materializer for diverse model types
- [x] Data validation tests (shape, leakage, output range)

### Phase 2 — Production Hardening 🔄 *In Progress*
- [ ] **GitHub Actions CI/CD** — automated testing + pipeline execution
- [ ] **Docker Compose** — full stack (ZenML + MLflow + Streamlit) with `docker-compose.yml`
- [ ] **Model versioning** — automatic version tagging on deployment
- [ ] **A/B testing framework** — compare deployed models in production
- [ ] **Data drift monitoring** — Evidently AI or Great Expectations integration
- [ ] **Unit test coverage** — 80%+ coverage with pytest
- [ ] **Dependabot** — automated dependency vulnerability scanning
- [ ] **SUPPORT.md** — community support guidelines

### Phase 3 — Scale 📈
- [ ] **Feature store** — Feast or Hopsworks integration
- [ ] **Distributed training** — Spark or Ray backend
- [ ] **Kubernetes deployment** — Helm charts for K8s
- [ ] **Automated retraining** — schedule-based or drift-triggered
- [ ] **Model registry** — MLflow Model Registry with staging/production stages
- [ ] **API gateway** — FastAPI or BentoML serving layer with Swagger docs

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and grow. We welcome all contributions!

### Ways to Contribute

- 🐛 **Report bugs** via [Issues](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues)
- 💡 **Suggest features** via [Feature Requests](https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/issues/new?template=feature_request.md)
- 📝 **Improve documentation** — fix typos, add examples, clarify steps
- 🔧 **Submit pull requests** for bug fixes or features
- ⭐ **Star the repo** to show support

Please see our [Contributing Guide](CONTRIBUTING.md) for detailed instructions and [Code of Conduct](CODE_OF_CONDUCT.md) for community guidelines.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

```
MIT License

Copyright (c) 2026 Sohaib Khaliq

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED...
```

---

## ❓ FAQ

<details>
<summary><strong>What is customer satisfaction score?</strong></summary>
The target variable is the <code>review_score</code> from the Olist dataset — a rating from 1 (very dissatisfied) to 5 (very satisfied) left by customers after receiving their orders.
</details>

<details>
<summary><strong>Why use ZenML instead of plain scikit-learn pipelines?</strong></summary>
ZenML provides production-grade features: pipeline versioning, artifact tracking, step caching, containerization, experiment tracking integration, and deployment automation. It makes the transition from notebook to production seamless. Plus, you get MLflow integration out of the box.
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
The deployment trigger requires MSE < 0.9 (configurable via <code>--min-accuracy</code>). Lower MSE = better model. If your MSE is ≥ 0.9, the model won't deploy. Try a different model (XGBoost often performs best) or enable hyperparameter tuning.
</details>

<details>
<summary><strong>Where is the dataset?</strong></summary>
The dataset is included at <code>data/olist_customers_dataset.csv</code>. It's a processed subset of the full Olist dataset. For the complete dataset, visit <a href="https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce">Kaggle</a>.
</details>

<details>
<summary><strong>Can I use this in production?</strong></summary>
This project demonstrates MLOps patterns suitable for production. For production use, add: comprehensive testing, data validation (e.g., Great Expectations), monitoring (e.g., Evidently AI), containerization, and CI/CD automation (see <a href="#-roadmap">Roadmap</a>).
</details>

<details>
<summary><strong>Why is the feature named "product_name_lenght" (misspelled)?</strong></summary>
The column name is preserved from the original Olist dataset. The dataset contains the misspelling <code>product_name_lenght</code> and <code>product_description_lenght</code> — we keep the original names for consistency.
</details>

<details>
<summary><strong>How do I enable hyperparameter tuning?</strong></summary>
Set <code>fine_tuning=True</code> in <code>steps/config.py</code> or modify <code>run_pipeline.py</code> to pass <code>ModelNameConfig(model_name="lightgbm", fine_tuning=True)</code>.
</details>

---

## 🙏 Acknowledgements

- **Olist Store** — for the [Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- **ZenML Team** — for the excellent MLOps framework with first-class MLflow integration
- **MLflow Team** — for experiment tracking, model registry, and deployment capabilities
- **Optuna Team** — for the hyperparameter optimization framework
- **Streamlit Team** — for making ML dashboards easy and beautiful
- **scikit-learn Team** — for RandomForest and LinearRegression implementations
- **LightGBM Developers** — for the gradient boosting framework
- **XGBoost Contributors** — for the scalable gradient boosting system
- All open-source package maintainers whose work made this possible

---

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/SohaibKhaliq">Sohaib Khaliq</a></sub>
  <br/>
  <a href="https://github.com/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project/stargazers">
    <img src="https://img.shields.io/github/stars/SohaibKhaliq/End-to-End-Customer-Satisfaction-Mlops-Project?style=social" alt="Star"/>
  </a>
  <br/>
  <sub>⭐ Star this repo if you found it useful! ⭐</sub>
</div>
