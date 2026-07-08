# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Project Overview

This project predicts whether a patient has heart disease using machine learning classification algorithms. The workflow includes data preprocessing, exploratory data analysis (EDA), model training, evaluation, and model saving for deployment.

---

## 📂 Dataset

- **Dataset:** UCI Heart Disease Dataset
- **Samples:** 1,025
- **Features:** 13 clinical features
- **Target:**
  - 0 = No Heart Disease
  - 1 = Heart Disease

After removing duplicate patient records:

- Samples: **302**
- Features: **13**

---

## 🛠️ Project Pipeline

1. Load Dataset
2. Data Inspection
3. Remove Duplicate Records
4. Exploratory Data Analysis (EDA)
5. Feature Scaling using StandardScaler
6. Train-Test Split (80:20)
7. Train Multiple Machine Learning Models
8. Model Evaluation
9. Save Best Model

---

## 🤖 Machine Learning Models

- Logistic Regression
- Random Forest
- Support Vector Machine (SVM)
- Decision Tree

---

## 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1-score | AUC |
|--------|---------:|----------:|--------:|---------:|----:|
| Logistic Regression | **80.33%** | 80.00% | 84.85% | 82.35% | 0.871 |
| Random Forest | 75.41% | 76.47% | 78.79% | 77.61% | 0.871 |
| SVM | 77.05% | 77.14% | 81.82% | 79.41% | 0.845 |
| Decision Tree | 77.05% | 78.79% | 78.79% | 78.79% | 0.769 |

---

## 🏆 Best Performing Model

**Logistic Regression**

- Accuracy: **80.33%**
- Precision: **80.00%**
- Recall: **84.85%**
- F1-score: **82.35%**
- AUC: **0.871**

---

## 📈 Visualizations

The project includes:

- Target Distribution
- Correlation Heatmap
- Confusion Matrix
- ROC Curve Comparison

---

## 📦 Python Libraries

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- joblib

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## ▶️ How to Run

Clone the repository:

```bash
git clone https://github.com/yourusername/heart-disease-prediction.git
```

Open the notebook:

```
Heart_Disease_Prediction.ipynb
```

Run all cells to reproduce the results.

---

## 📁 Repository Structure

```
heart-disease-prediction/
│
├── Heart_Disease_Prediction.ipynb
├── heart.csv
├── heart.pkl
├── requirements.txt
├── README.md
├── images/
│   ├── target_distribution.png
│   ├── correlation_heatmap.png
│   ├── confusion_matrix.png
│   └── roc_curve.png
```

---

## 👨‍💻 Author

Nersiya
