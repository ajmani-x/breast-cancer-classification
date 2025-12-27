# 🩺 Breast Cancer Classification using Logistic Regression

This project builds a machine learning model to classify breast cancer tumors as **malignant** or **benign** using the Breast Cancer Wisconsin dataset from `sklearn`.

The goal is to apply Logistic Regression, perform basic EDA, evaluate the model, and understand how classification works in practice.

---

## 📊 Dataset

- Source: `sklearn.datasets.load_breast_cancer()`
- Samples: 569
- Features: 30 numeric features related to cell nuclei
- Target:
  - 0 → Malignant
  - 1 → Benign

---

## 🔍 Exploratory Data Analysis (EDA)

Performed basic EDA using pandas:
- `.head()`, `.tail()`
- `.info()`, `.shape()`
- `.describe()`
- Null value check

✔ No missing values found  
✔ All features are numeric

---

## ⚙️ Model Used

- Algorithm: **Logistic Regression**
- Library: `scikit-learn`
- Parameters:
  - `C = 100`
  - `max_iter = 150`

The dataset was split into training and testing sets using a 67:33 ratio.

---

## 📈 Model Evaluation

Evaluation metrics used:
- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-score)

### ✅ Accuracy Achieved: ≈ 96.8%

A confusion matrix was also plotted using matplotlib to visualize predictions.

---

## 📌 Results Summary

- Accuracy: ~96.8%
- High precision and recall for both malignant and benign classes
- Very few misclassifications as observed in the confusion matrix
- The model generalizes well on unseen test data

---

## 🔎 Hyperparameter Tuning

GridSearchCV was used to tune:
- `C`
- `max_iter`

Best cross-validation accuracy achieved: ≈ 95.8%

Since this was slightly lower than the base model’s test accuracy, the original model was retained.

---

## ▶️ How to Run

1. Clone this repository.

2. Navigate to the project directory.

3. Install required libraries.

4. Run the notebook or Python script to train and evaluate the model.

---

## 🧠 Key Learnings

- How Logistic Regression works for binary classification
- Importance of EDA before modeling
- Train-test split and evaluation
- Confusion matrix interpretation
- Basic hyperparameter tuning with GridSearchCV

---

## 🚀 Future Improvements

As I continue learning Machine Learning, I plan to enhance this project by adding:

- 🔹 Feature standardization (e.g., StandardScaler)
- 🔹 ROC curve and AUC score for better evaluation
- 🔹 Cross-validation score comparison
- 🔹 Model pipeline
- 🔹 Better visualizations

These will be incorporated once I study these topics in detail.

---

## 🛠️ Tech Stack

- Python  
- NumPy  
- Pandas  
- Matplotlib  
- Scikit-learn  

---

## 👤 Author

**Aryan Ajmani**  
Aspiring ML Engineer | Learning ML & DL fundamentals  
GitHub: https://github.com/ajmani-x

---

⭐ If you found this project helpful, feel free to star the repository!



