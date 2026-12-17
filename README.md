# Customer Churn Prediction – Model Comparison and Tuning

## Project Overview
This project focuses on predicting customer churn using machine learning classification algorithms. Three different models were compared using 5-fold cross-validation, and hyperparameter tuning was performed using GridSearchCV.

## Dataset
- Dataset: Subscription Churn Sample
- Total Records: 800
- Target Variable: `churned`
- Missing values were handled using preprocessing pipelines.

## Machine Learning Models
1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Evaluation Metrics

| Model | Precision | Recall | F1 Score | ROC-AUC |
|---|---:|---:|---:|---:|
| Logistic Regression | 0.6000 | 0.4898 | 0.5393 | 0.8036 |
| Decision Tree | 0.3556 | 0.3265 | 0.3404 | 0.5326 |
| Random Forest | 0.5312 | 0.3469 | 0.4198 | 0.7436 |
| Tuned Random Forest | 0.6071 | 0.3469 | 0.4416 | 0.7568 |

## Cross-Validation
- Used Stratified 5-Fold Cross-Validation.
- Evaluated models using Precision, Recall, F1 Score, and ROC-AUC.

## Hyperparameter Tuning

GridSearchCV was applied to the Random Forest model.

**Parameters tested:**
- `n_estimators`: 100, 200
- `max_depth`: None, 5, 10
- `min_samples_split`: 2, 5

**Best Parameters:**
- `n_estimators`: 100
- `max_depth`: 10
- `min_samples_split`: 5

**Best Cross-Validation F1 Score:** 0.4560

## Final Model Selection

Logistic Regression achieved the highest F1 Score (0.5393) and ROC-AUC (0.8036). Therefore, it was selected as the best-performing model among the evaluated models.

## Business Recommendation

The model can help the customer retention team identify customers who may discontinue their subscriptions.

The business can use these predictions to:
- Identify customers at risk of leaving.
- Prioritize retention campaigns.
- Provide personalized offers.
- Improve customer engagement.
- Reduce customer churn.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Google Colab
- GitHub

## Project Notebook

[View Task 2 Notebook](Edvyro-Task-2-Model-Comparison/Edvyro_Task2_Model_Comparison.ipynb)
