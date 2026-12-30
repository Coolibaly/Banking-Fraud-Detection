# Credit Card Fraud Detection System

An end-to-end Machine Learning application designed to detect potentially fraudulent credit card transactions, explain model predictions, and support financial risk analysis.

## Overview

The **Credit Card Fraud Detection System** is a Machine Learning project focused on identifying suspicious financial transactions through predictive modeling and Explainable Artificial Intelligence (XAI).

The system analyzes transaction-related features to classify transactions as potentially fraudulent or legitimate. Beyond prediction, it provides interpretable explanations to help users understand the factors influencing each model decision.

The project combines Machine Learning, model calibration, Explainable AI, and Generative AI to build an interactive fraud detection and decision-support application.

## Key Features

- **Fraud Detection:** Classification of financial transactions using Machine Learning algorithms.
- **Data Processing:** Data validation, preprocessing, feature engineering, and categorical encoding.
- **Machine Learning:** Implementation and comparison of classification algorithms, including Random Forest and Logistic Regression.
- **Class Imbalance Handling:** Integration of class weighting and SMOTE techniques.
- **Probability Calibration:** Calibration of model predictions for more reliable probability estimates.
- **Explainable AI (XAI):** Model interpretation using SHAP and LIME.
- **AI-Powered Reporting:** Generation of natural-language explanations and fraud alert reports using Claude.
- **Risk Governance:** Human-in-the-loop review principles and false-positive monitoring.
- **Interactive Dashboard:** Visualization and exploration of predictions through a Streamlit interface.
- **Docker Support:** Containerized application deployment.

## Technologies & Tools

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Imbalanced Learning | Imbalanced-learn, SMOTE |
| Explainable AI | SHAP, LIME |
| Generative AI | Anthropic Claude API |
| Data Visualization | Streamlit |
| Deployment | Docker, Docker Compose |
| Development | Git, GitHub |

## System Architecture

The project follows a modular architecture organized around the main stages of a Machine Learning pipeline:

1. **Data Ingestion:** Loading and validating transaction datasets.
2. **Data Preprocessing:** Data cleaning, transformation, and feature engineering.
3. **Model Training:** Training and comparing fraud classification models.
4. **Probability Calibration:** Improving the reliability of prediction probabilities.
5. **Model Explainability:** Identifying the features contributing to individual predictions.
6. **AI Report Generation:** Converting technical explanations into understandable risk reports.
7. **Application Interface:** Interacting with the detection system through a Streamlit dashboard.

## Project Structure

```text
FRAUD_DETECTOR_PROJECT/
│
├── app.py
├── train_pipeline.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
│
├── src/
│   ├── data.py
│   ├── model.py
│   ├── explain.py
│   └── llm_explain.py
│
├── data/
├── models/
│
└── demo/
    └── demo.html
```

## Installation & Execution

### 1. Clone the repository

```bash
git clone https://github.com/Coolibaly/FRAUD_DETECTOR_PROJECT.git
cd FRAUD_DETECTOR_PROJECT
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Run the application

```bash
streamlit run app.py
```

### Alternative: Docker

```bash
docker compose up --build
```

Access the application at:

http://localhost:8501

## AI & Explainability

The system integrates explainable Machine Learning techniques to make model predictions more transparent.

- **SHAP:** Identifies the contribution of individual features to model predictions.
- **LIME:** Provides local explanations for individual transaction classifications.
- **Claude API:** Transforms technical explanations into natural-language reports designed for non-technical users.

## Disclaimer

This project is developed for educational, research, and demonstration purposes. It is not a production-ready banking fraud prevention system. Model predictions should be interpreted in the context of the dataset used, and suspicious transactions should be subject to human review.

## Author

**Coulibaly Latif**

Data Science | Machine Learning | Quantitative Finance | Financial Risk Analytics

[GitHub](https://github.com/Coolibaly)

---

*Exploring the intersection of Machine Learning, Explainable AI, and Financial Risk Management.*
