# AI-ML Internship – Task 5  
## Train-Test Split and Model Evaluation

---

## 📌 Objective  
The objective of this task is to understand and implement **train–test split**, train a **Logistic Regression model**, and evaluate its performance using standard classification metrics.

---

## 📂 Dataset  
**Heart Disease Dataset**

- Contains medical attributes related to heart health
- Target variable: `target`
  - `1` → Heart disease present  
  - `0` → No heart disease  

---

## 🛠 Tools & Libraries Used  
- Python  
- Pandas  
- Scikit-learn  
- Joblib  
- Jupyter Notebook  

---

## 🔍 Steps Performed

### 1. Dataset Loading  
- Loaded the Heart Disease dataset using Pandas
- Verified dataset structure and column information

---

### 2. Feature and Target Separation  
- Features (`X`) created by dropping the target column
- Target variable (`y`) selected as `target`

---

### 3. Train–Test Split  
- Dataset split into training and testing sets
- 80% data used for training, 20% for testing
- Used `random_state=42` for reproducibility

---

### 4. Model Training  
- Trained a **Logistic Regression** model
- Increased `max_iter` to ensure proper convergence

---

### 5. Model Prediction  
- Predictions generated on the test dataset

---

### 6. Model Evaluation  
The model was evaluated using the following metrics:

- **Accuracy** – Overall correctness of predictions  
- **Precision** – Correctness of positive predictions  
- **Recall** – Ability to identify actual positive cases  

A **confusion matrix** was also generated to visualize:
- True Positives  
- True Negatives  
- False Positives  
- False Negatives  

---

### 7. Model Saving  
- The trained Logistic Regression model was saved using `joblib`



---

## 📦 Deliverables  
- ✔ Trained Logistic Regression model  
- ✔ Evaluation report with metrics and confusion matrix  

---

## 🎯 Final Outcome  

The intern successfully understands and applies **model evaluation fundamentals**, including:
- Train–test split  
- Logistic Regression training  
- Prediction generation  
- Accuracy, Precision, and Recall evaluation  
- Confusion Matrix interpretation  

This task demonstrates the ability to evaluate classification models effectively.

---

## 📁 Repository Structure


**Saved file:**
