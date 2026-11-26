# Explainable AI for Early Detection of Phishing Websites Using Machine Learning

**Course:** CSE 4385 — Artificial Intelligence and Expert System Lab Work  
**Institution:** Northern University Bangladesh (Department of Computer Science and Engineering)

## Overview
This project implements a Machine Learning-based phishing website detection system using the **PhiUSIIL Phishing URL (Website) Dataset** and applies **SHAP (SHapley Additive exPlanations)** to explain model predictions.

## Models & Tools
- **Language & Environment:** Python, Google Colab (with Google Drive mount)
- **Libraries:** Pandas, NumPy, Scikit-learn, SHAP, Matplotlib
- **Models:** Logistic Regression, Random Forest, Support Vector Machine (SVM)
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score, Confusion Matrix

## Project Structure
```text
AI_Phishing_Website_Detection/
├── data/          # Dataset folder (local reference; Colab uses Google Drive mount)
├── notebooks/     # Google Colab / Jupyter notebooks
├── results/       # Saved evaluation metrics, confusion matrices, and SHAP plots
├── src/           # Reusable Python helper scripts
├── .gitignore
├── requirements.txt
└── README.md
```

## Setup (Local Environment)
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```
