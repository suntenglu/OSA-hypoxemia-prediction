# Predicting Clinically Significant Nocturnal Hypoxemia in Patients With Suspected Obstructive Sleep Apnea
### A Machine Learning Study Based on 173 Home Sleep Tests

This repository contains the full machine learning pipeline used in the study:
**"Predicting Clinically Significant Nocturnal Hypoxemia in Patients With Suspected Obstructive Sleep Apnea:  
A Machine Learning Study Based on 173 Home Sleep Tests".**

The project aims to develop and evaluate machine learning models to predict clinically significant nocturnal hypoxemia  
(e.g., ODI ≥ 15, SpO₂ nadir < 85%, T90 > 10%) using structured data derived from *Home Sleep Test (HST)* recordings.

---

## 📌 Overview

- **Population:** 173 adults with suspected OSA who underwent Type III home sleep monitoring  
- **Outcome:** Clinically significant nocturnal hypoxemia  
- **Predictors:** Demographics, symptoms, anthropometrics, questionnaire data, and HST-derived features  
- **Models included:**
  - Logistic Regression
  - Random Forest
  - Gradient Boosting Machine (GBM)
  - XGBoost
  - Support Vector Machine (SVM)
  - Multilayer Perceptron (MLP)

- **Interpretability:**  
  - SHAP summary plots  
  - SHAP force plots  
  - Feature importance ranking

- **Performance Metrics:**  
  - AUC  
  - Accuracy  
  - Sensitivity / Specificity  
  - Calibration curve  

---

## 📁 Project Structure

