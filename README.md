# Titanic Survival Classification

**Author:** Ankit Paul | **Student ID:** BWU/BCA/24/477

## Workflow
- **Exploratory Data Analysis (EDA):** Inspect dataset distributions, missing values, survival rates by gender and passenger class, and fare patterns.
- **Leak-Free Preprocessing Pipeline:** Drop redundant/high-missing columns, split train/test before transformations, impute missing values using train statistics, cap outliers via train IQR bounds, and apply `StandardScaler` + `OneHotEncoder` inside a `scikit-learn` `ColumnTransformer` / `Pipeline`.
- **Model Evaluation:** Train and compare **Decision Tree**, **Logistic Regression**, **Support Vector Machine (SVM)**, and **Random Forest** using accuracy scores, classification reports, and confusion matrices.
