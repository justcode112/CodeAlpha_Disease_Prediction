# 🏥 Disease Prediction Using Machine Learning

## 📌 Project Overview

This project was developed as part of the **CodeAlpha Machine Learning Internship**.

The objective of this project is to predict whether a patient has a disease based on medical diagnostic features using Machine Learning classification algorithms. The project follows the complete Machine Learning pipeline, including data loading, preprocessing, exploratory data analysis (EDA), feature engineering, model training, evaluation, and model saving.

The Breast Cancer Wisconsin dataset from Scikit-learn was used for this project.

---

## Objective

To build an accurate machine learning model that predicts whether a breast tumor is **Malignant** or **Benign** using patient medical measurements.

This project helps demonstrate how machine learning can assist healthcare professionals in disease diagnosis.

---

## Dataset

**Dataset Name:** Breast Cancer Wisconsin Dataset

**Source:** Scikit-learn Built-in Dataset

The dataset contains **569 patient records** with **30 medical features** extracted from digitized images of breast tissue samples.

### Target Variable

| Value | Meaning               |
|-------|---------              |
| 0     | Malignant (Cancerous) |
| 1     | Benign (Non-Cancerous)|

---

## Features Used

Some important features include:

- Mean Radius
- Mean Texture
- Mean Perimeter
- Mean Area
- Mean Smoothness
- Mean Compactness
- Mean Concavity
- Mean Symmetry
- Radius Error
- Texture Error
- Area Error
- Worst Radius
- Worst Texture
- Worst Perimeter
- Worst Area
- Worst Smoothness
- Worst Compactness

A new feature (**Mean Radius to Area Ratio**) was also created during feature engineering.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

---

## Machine Learning Workflow

## 1. Import Libraries

Imported all required Python libraries for data manipulation, visualization, machine learning, and model saving.

---

## 2. Load Dataset

Loaded the Breast Cancer dataset directly from Scikit-learn.

---

## 3. Data Exploration

Performed the following:

- Viewed first five rows
- Checked dataset shape
- Checked data types
- Generated summary statistics
- Verified missing values
- Checked duplicate records

---

## 4. Exploratory Data Analysis (EDA)

Created visualizations including:

- Disease Distribution
- Correlation Heatmap
- Feature Importance
- Confusion Matrix
- ROC Curve

These visualizations helped understand relationships between features and the target variable.

---

## 5. Feature Engineering

Created a new feature:

*Mean Radius to Area Ratio

This feature helps capture the relationship between tumor radius and tumor area.

---

## 6. Data Preprocessing

The following preprocessing steps were performed:

- Feature Selection
- Train-Test Split
- Feature Scaling using StandardScaler

---

## Machine Learning Models Used

Three supervised machine learning algorithms were implemented and compared.

## Logistic Regression

A linear classification algorithm used as the baseline model.

---

## Decision Tree Classifier

A tree-based algorithm capable of learning non-linear decision boundaries.

---

## Random Forest Classifier

An ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy and reduce overfitting.

---

## Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC Score
- Classification Report
- Confusion Matrix

The best-performing model was selected based on these evaluation metrics.

---

## Visualizations

The project generates the following graphs:

- Disease Distribution
- Correlation Heatmap
- Confusion Matrix
- ROC Curve
- Feature Importance

All graphs are stored inside the **images/** folder.

---

## Requirements

- Python 3.10+
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib
- Jupyter Notebook

---

## Results

The machine learning models successfully classified breast tumors as **Malignant** or **Benign** based on medical diagnostic features.

The models were compared using multiple evaluation metrics, and the best-performing model was selected. The trained model was saved using Joblib for future predictions.

---

## Future Improvements

Possible enhancements include:

- Hyperparameter tuning using GridSearchCV
- Cross-validation
- Model deployment using Flask or Streamlit

---

## Author

Kirti Shukla

Machine Learning Intern

---

## ⭐ If you found this project helpful, please consider giving it a star
