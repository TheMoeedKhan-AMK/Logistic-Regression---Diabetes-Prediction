# Logistic-Regression - Diabetes Prediction
A Logistic Regression model to predict whether a patient has diabetes based on health-related measurements.

### 1. Project Overview: The objective of this project is to build a Logistic Regression model to predict whether a patient has diabetes based on health-related measurements.
- This is a binary classification problem.

### 2.  Dataset Overview:
- Dataset contains 768 records and 9 columns.
- Target Variable: `Outcome`
  - 0 = Non-diabetic
  - 1 = Diabetic
- Input Features:
  - Pregnancies
  - Glucose
  - BloodPressure
  - SkinThickness
  - Insulin
  - BMI
  - DiabetesPedigreeFunction
  - Age

### 3. Data Understanding
- Explored dataset structure, data types and statistical summaries.
- Checked target class distribution.
- Identified suspicious zero values in Glucose, BloodPressure, SkinThickness, Insulin and BMI.
- Checked for duplicate records (none found).
- Used histograms and boxplots to understand feature distributions and identify potential outliers.

### 4. Data Preprocessing
- Two imputation approaches were explored:
- - **Experiment 1 – Median Imputation**
    Replaced suspicious zeros with missing values (NaN).
    Used the median to fill missing values.
    Applied StandardScaler to prepare features for Logistic Regression.

**Experiment 2 – KNN Imputation**
- - Used KNN Imputer with 5 nearest neighbors.
    Applied feature scaling before imputation because KNN relies on distances between observations.
    The dataset was split into 80% training data and 20% testing data using stratified sampling.

### 5. Model Training
Two Logistic Regression models were trained using Scikit-learn:

**Model 1: Median Imputation**

**Model 2: KNN Imputation**
Both models used the same train-test split for comparison.

### 6. Model Evaluation
- Metric
- Median Imputation
- KNN Imputation
- Accuracy
  - 70.78%
  - 70.13%
- Precision (Class 1)
  - 60%
  - 59%
- Recall (Class 1)
  - 50%
  - 48%

- F1-Score (Class 1)
  - 54.55%
  - 53.06%

Confusion matrices and classification reports were also used to examine model performance across both classes.

### 7. Project Conclusion

- Median Imputation performed slightly better than KNN Imputation across the evaluation metrics in our experiment.
- However, both models struggled to identify diabetic cases, with the Median Imputation model achieving only 50% recall for Class 1.
- This project helped us understand dataset exploration, missing-value handling, feature scaling, Logistic Regression training and classification evaluation.
- Note: These results are from a single train-test split. The model is an educational project and is not intended for clinical diagnosis.
