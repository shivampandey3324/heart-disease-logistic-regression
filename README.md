
# ❤️ Heart Disease Prediction using Logistic Regression

## 📌 Project Overview
This project applies **Logistic Regression** to predict the likelihood of heart disease based on patient health attributes such as age, cholesterol, and blood pressure.  
It was developed as part of a Machine Learning coursework assignment to demonstrate understanding of supervised learning, preprocessing, and model evaluation.

---

## 🧑‍💻 Author
- **Name:** Shivam  
- **Course:** Machine Learning  
- **Instructor:** Dr. ABC  
- **Date:** November 2025  

---

## 📂 Dataset
- Source: [UCI Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease) (Cleveland subset)  
- Format: CSV (`heart.csv`)  
- Target variable: `target` (1 = disease present, 0 = no disease)  
- Features include:
  - `age`, `sex`, `cp` (chest pain type), `trestbps` (resting blood pressure),  
  - `chol` (cholesterol), `fbs` (fasting blood sugar), `restecg` (ECG results),  
  - `thalach` (max heart rate), `exang` (exercise-induced angina),  
  - `oldpeak`, `slope`, `ca`, `thal`.

---

## ⚙️ Implementation Details
- **Language:** Python  
- **Libraries:** pandas, numpy, scikit-learn, matplotlib, seaborn  
- **Preprocessing:**
  - Missing value imputation (median for numeric, most frequent for categorical)
  - Standardization of numeric features
  - One-hot encoding for categorical features
- **Model:** Logistic Regression (`max_iter=1000`, solver = `lbfgs`)  
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score, ROC-AUC  
- **Validation:** 5-fold Stratified Cross-Validation  

---

## 📊 Results
- **Accuracy:** ~85%  
- **Precision:** ~84%  
- **Recall:** ~85%  
- **F1-score:** ~84%  
- **ROC-AUC:** ~0.83  

### Visualizations
- Confusion Matrix  
- ROC Curve  
- Correlation Heatmap (EDA)  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/heart-disease-logistic-regression.git
   cd heart-disease-logistic-regression
