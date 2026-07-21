# Customer Churn Prediction using Logistic Regression

## Student Details

- **Name:** Vansheeka Jain
- **Course:** B.Tech CSE
- **Subject:** Artificial Intelligence and Machine Learning
- **Assignment:** 2
- **Topic:** Customer Churn Prediction using Logistic Regression

---

## Problem Statement

A telecommunications company wants to predict whether a customer is likely to leave (churn) based on demographic information and service usage. The objective is to build a Logistic Regression model that accurately predicts customer churn, helping the company improve customer retention.

---

## Dataset

- **Dataset:** Telco Customer Churn Dataset
- **Source:** Kaggle
- **Records:** 7043 customers
- **Target Variable:** Churn

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Jupyter Notebook

---

## Project Workflow

### 1. Data Understanding
- Loaded the dataset using Pandas.
- Displayed the first five records.
- Identified numerical features.
- Identified categorical features.
- Identified the target variable.

### 2. Data Preprocessing
- Checked for missing values.
- Replaced blank values in the TotalCharges column with NaN.
- Filled missing values using the median.
- Dropped the customerID column.
- Encoded categorical variables using Label Encoding.
- Split the dataset into 80% training and 20% testing.

### 3. Model Building
- Imported LogisticRegression from Scikit-learn.
- Trained the Logistic Regression model on the training dataset.

### 4. Prediction
- Predicted customer churn on the test dataset.

### 5. Model Evaluation
- Calculated Accuracy Score.
- Generated Confusion Matrix.
- Generated Classification Report.

---

## Results

The Logistic Regression model successfully classified customers into churn and non-churn categories. The model was evaluated using accuracy, confusion matrix, precision, recall, and F1-score.

---

## Conclusion

This project demonstrates how Logistic Regression can be used to predict customer churn using demographic and service-related information. After preprocessing the data and training the model, its performance was evaluated using standard classification metrics. The developed model can assist telecommunication companies in identifying customers who are likely to churn, enabling them to take proactive retention measures.

---

## Future Scope

- Hyperparameter tuning
- Feature Scaling
- Feature Selection
- Random Forest Classifier
- Decision Tree Classifier
- Support Vector Machine
- XGBoost
- Deep Learning Models