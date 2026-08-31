# Customer Churn Prediction Using Supervised Machine Learning

## Project Overview

This project develops a supervised machine learning system to predict customer churn using the Telco Customer Churn dataset.

The objective is to identify customers who are likely to leave the service and provide insights that can support customer retention strategies.

## Objectives

- Analyze customer churn patterns
- Perform exploratory data analysis
- Clean and preprocess customer data
- Engineer machine learning features
- Train classification models
- Compare Logistic Regression and Random Forest
- Validate model performance using stratified cross-validation
- Evaluate models using multiple classification metrics
- Identify important predictive features
- Interpret the results from a business perspective

## Dataset

The project uses the Telco Customer Churn dataset.

The dataset contains 7,043 customer records and 21 variables.

The target variable is:

- `Churn = Yes` → Customer churned
- `Churn = No` → Customer did not churn

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- VS Code
- Git and GitHub

## Project Workflow

1. Data Loading
2. Data Understanding
3. Exploratory Data Analysis
4. Data Cleaning
5. Feature Engineering
6. Train-Test Split
7. Data Preprocessing
8. Logistic Regression
9. Random Forest
10. Cross-Validation
11. Model Evaluation
12. Feature Importance Analysis
13. Business Interpretation

## Data Cleaning

The `TotalCharges` column was converted from text to numeric format.

The dataset contained 11 missing `TotalCharges` values. These records corresponded to customers with zero tenure, so the missing values were replaced with zero.

Duplicate rows and duplicate customer IDs were also checked.

## Models

### Logistic Regression

Logistic Regression was used as an interpretable baseline classification model.

### Random Forest

Random Forest was used as a non-linear ensemble model for comparison.

## Model Performance

| Model | Accuracy | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 80.70% | 66.04% | 56.15% | 60.69% | 84.22% |
| Random Forest | 79.49% | 64.12% | 51.60% | 57.19% | 82.69% |

### Cross-Validation

| Model | Mean CV F1 | CV F1 Std |
|---|---:|---:|
| Logistic Regression | 59.26% | 3.03% |
| Random Forest | 54.44% | 2.98% |

## Final Model

Logistic Regression was selected as the final model because it achieved the higher test-set F1 score and stronger mean cross-validation F1 score.

The final model achieved:

- Accuracy: 80.70%
- Precision: 66.04%
- Recall: 56.15%
- F1 Score: 60.69%
- ROC-AUC: 84.22%

## Business Interpretation

The model can be used to identify customers who may be at risk of churn.

The recall of 56.15% indicates that the model identifies a little more than half of the actual churners. This means that some potential churners are still missed and additional model optimization could be valuable.

The ROC-AUC of 84.22% indicates good discrimination between churn and non-churn customers.

## Feature Analysis

Random Forest feature importance was used to identify influential predictors.

Important numerical variables included:

- TotalCharges
- tenure
- MonthlyCharges

These variables can provide useful signals when analyzing customer churn behavior.

## Strengths

- Reproducible preprocessing pipeline
- Stratified train-test split
- Five-fold stratified cross-validation
- Multiple evaluation metrics
- Confusion matrix analysis
- ROC curve analysis
- Feature importance analysis
- Business-oriented interpretation

## Limitations

- Churn recall is moderate
- The dataset has class imbalance
- Only two classification algorithms were compared
- The default classification threshold was used
- Feature importance does not establish causal relationships
- Model performance may change on new customer populations

## Future Improvements

Potential improvements include:

- Hyperparameter tuning
- Class-weighted models
- Threshold optimization
- Additional classification algorithms
- Feature engineering
- Probability calibration
- Temporal validation using future customer data

## Project Structure

```text
Week4_Customer_Churn_Prediction/
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│
├── notebooks/
│   └── customer_churn_prediction.ipynb
│
├── outputs/
│   ├── figures/
│   └── results/
│
├── src/
│
├── README.md
└── requirements.txt
```

## Conclusion

This project demonstrates the use of supervised machine learning for customer churn prediction.

Logistic Regression provided the strongest overall performance among the evaluated models. The results demonstrate that machine learning can provide useful churn-risk predictions while also highlighting the need for further optimization to improve the detection of customers who are likely to leave.

## Author

Raja Shekar Ponnam
