# Customer Churn Prediction Using Machine Learning

## Project Overview
This project uses Machine Learning algorithms to predict whether a telecom customer is likely to leave a service provider.

The goal is to identify potential customer churn and help businesses understand customer retention.

## Dataset
- **Dataset:** Telco Customer Churn
- **Source:** [Kaggle – Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Records:** 7,043 customers
- **Features:** Customer demographics, services, contract details and billing information.
- **Target:** Churn

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Workflow
1. Data loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Categorical feature encoding
5. Splitting data into training and testing sets
6. Training Machine Learning models
7. Model evaluation and comparison
8. Hyperparameter tuning
9. Customer churn prediction

## Machine Learning Algorithms
- Logistic Regression
- Decision Tree
- Random Forest
- Tuned Random Forest

## Model Comparison

| Model | Accuracy | Churn F1-score |
|---|---:|---:|
| Logistic Regression | 80.7% | 0.609 |
| Decision Tree | 79.4% | 0.582 |
| Original Random Forest | 76.2% | 0.618 |
| Tuned Random Forest | 75.6% | 0.629 |

The Tuned Random Forest achieved the highest churn F1-score and recall (77.8%).

## Prediction System
The trained model predicts whether a customer may churn and provides a churn probability.

## Project Files
- `Customer_Churn_Prediction.ipynb` – Complete project notebook.
- `Telco-Customer-Churn.csv` – Dataset.
- `customer_churn_model.pkl` – Saved trained model.

## Conclusion
This project demonstrates how Machine Learning can be used to analyse customer behaviour and predict customer churn. The Tuned Random Forest model achieved the highest churn F1-score among the evaluated models.

## Author
Yuvashree V
