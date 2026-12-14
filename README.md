# Healthcare Risk Stratification App

An end-to-end machine learning project that predicts patient risk levels (**High Risk** vs **Low Risk**) using clinical, demographic, and lab test data.

## Required Libraries
- `streamlit`
- `pandas`
- `numpy`
- `scikit-learn`
- `matplotlib`
- `joblib`

## Project Files
- `Risk_model1.ipynb` — Data cleaning, feature engineering, and Logistic Regression model training.
- `Risk_Model.py` — Streamlit web application for real-time risk prediction.
- `risk_model.pkl` — Saved ML model.
- `patients (1).csv`, `diagnoses (1).csv`, `outcomes (1).csv`, `labs (1).csv` — Datasets.

## How to Run
```bash
pip install streamlit pandas numpy scikit-learn matplotlib joblib
streamlit run Risk_Model.py
