# Databricks Simple MLOps Demo

A comprehensive MLOps demonstration notebook for Databricks with Unity Catalog integration.

## 📋 Overview

This repository contains a production-ready MLOps demo showcasing best practices for machine learning operations on Databricks platform.

## 🎯 Features

- **Experiment Tracking** with MLflow
- **Unity Catalog Model Registry** with alias-based deployment
- **Model Signatures** for governance and validation
- **Automated Retraining Pipelines** with quality gates
- **Model Validation** with performance thresholds
- **Data Drift Monitoring** for production models

## 🗂️ Repository Structure

```
mlops/
├── MLOps_Demo_Databricks.ipynb    # Main demo notebook
└── README.md                       # This file
```

## 🚀 Getting Started

### Prerequisites

- Databricks workspace (Community Edition or higher)
- Unity Catalog enabled
- Catalog: `amine_charot`
- Schema: `mlops`

### Installation

1. Upload the notebook to your Databricks workspace
2. Run the first cell to install dependencies:
   ```python
   %pip install mlflow scikit-learn pandas numpy scipy --quiet
   dbutils.library.restartPython()
   ```

3. Run all cells sequentially

## 📊 Dataset

The demo uses a synthetic **Customer Churn Prediction** dataset with realistic business features:
- Customer demographics (age, tenure)
- Usage patterns (monthly charges, products)
- Service interactions (support calls)
- Contract details

## 🔄 MLOps Workflow

```
Data → Train → Track → Register → Validate → Deploy → Monitor
         ↓       ↓        ↓          ↓         ↓        ↓
       MLflow  Metrics  Unity    Thresholds  Aliases  Drift
                        Catalog              Detection
```

## 🏷️ Unity Catalog Aliases

The notebook demonstrates modern alias-based deployment:

- **`champion`** - Best performing model
- **`staging`** - Model under validation
- **`production`** - Deployed model serving traffic

### Loading Models

```python
# Load champion model
model = mlflow.pyfunc.load_model('models:/amine_charot.mlops.customer_churn_classifier@champion')

# Load production model
model = mlflow.pyfunc.load_model('models:/amine_charot.mlops.customer_churn_classifier@production')
```

## 🤖 Automation

### Scheduling with Databricks Jobs

1. Go to **Workflows** → **Jobs**
2. Create a new job
3. Add the notebook as a task
4. Set schedule (daily, weekly, etc.)
5. Configure alerts for failures

### Performance Thresholds

- **F1 Score**: ≥ 0.70 for production deployment
- **Recall**: ≥ 0.65 to catch churning customers

## 📈 Monitoring

The notebook includes data drift detection using:
- Kolmogorov-Smirnov tests
- Feature distribution comparison
- Automated retraining triggers

## 🔐 Unity Catalog Benefits

- **Governance**: Fine-grained access control
- **Lineage**: Track data and model provenance
- **Versioning**: Automatic model versioning
- **Validation**: Input/output schema enforcement
- **Auditing**: Complete audit trail

## 📚 What You'll Learn

1. Setting up MLflow experiments with Unity Catalog
2. Training multiple models with hyperparameter tracking
3. Model signature creation for UC compliance
4. Alias-based model deployment (champion/staging/production)
5. Automated validation and promotion workflows
6. Data drift detection techniques
7. Production-ready MLOps patterns

## 🛠️ Technologies Used

- **MLflow** - Experiment tracking and model registry
- **Unity Catalog** - Data and ML governance
- **Scikit-learn** - Machine learning models
- **Pandas/NumPy** - Data manipulation
- **SciPy** - Statistical analysis

## 📖 Documentation

For more information on Databricks MLOps:
- [MLflow Documentation](https://mlflow.org/docs/latest/index.html)
- [Unity Catalog Documentation](https://docs.databricks.com/data-governance/unity-catalog/index.html)
- [Model Signatures](https://mlflow.org/docs/latest/model/signatures.html)

## 🤝 Contributing

This is a demo repository. Feel free to fork and adapt for your use case.

## 📧 Contact

For questions or feedback, please open an issue in this repository.

## ⚖️ License

This project is provided as-is for educational and demonstration purposes.

---

**Built with ❤️ for MLOps best practices on Databricks**

