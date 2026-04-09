# Breast Cancer Prediction - Machine Learning Task 4 🚀

This repository contains the implementation of **Task 4** from my Machine Learning internship. The project focuses on predicting whether a tumor is **malignant or benign** using classification algorithms.

## 📌 Project Overview

In this project, I worked on the **Breast Cancer dataset** and built multiple machine learning models to classify tumors. The workflow includes data preprocessing, feature scaling, model training, evaluation, and performance optimization.

## 🎯 Objectives

* Perform data preprocessing and feature scaling
* Train classification models on medical data
* Evaluate models using performance metrics
* Improve model performance using hyperparameter tuning

## 📊 Dataset

* Breast Cancer Dataset (from `sklearn.datasets` / CSV)
* Features include tumor characteristics such as radius, texture, smoothness, etc.
* Target:

  * `0` → Malignant
  * `1` → Benign

## 🛠️ Technologies Used

* Python
* Pandas, NumPy
* Matplotlib, Seaborn
* Scikit-learn
* Jupyter Notebook

## 🤖 Models Implemented

* Logistic Regression
* Logistic Regression (with class balancing)
* Decision Tree Classifier

## ⚙️ Workflow

1. Data Loading
2. Data Preprocessing
3. Train-Test Split
4. Feature Scaling using StandardScaler
5. Model Training
6. Model Evaluation
7. Hyperparameter Tuning using GridSearchCV

## 📈 Model Evaluation

The models were evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report
* ROC Curve and AUC Score

## 📊 Visualizations

* Confusion Matrix Heatmap
* ROC Curve
* Actual vs Predicted Plot

## 🚀 Key Highlights

* Applied **StandardScaler** for feature normalization
* Compared multiple models for better performance
* Used **class_weight='balanced'** to handle class imbalance
* Improved model using **GridSearchCV**

## ▶️ How to Run

1. Clone the repository:

```
git clone https://github.com/your-username/repository-name.git
```

2. Install dependencies:

```
pip install -r requirements.txt
```

3. Run the notebook:

```
jupyter notebook Task4_ML.ipynb
```

## 📌 Conclusion

This project demonstrates how machine learning can be effectively used for medical data classification. It also highlights the importance of preprocessing, model selection, and performance evaluation.

## 📌 Acknowledgment

This project is part of my Machine Learning Internship learning journey.

