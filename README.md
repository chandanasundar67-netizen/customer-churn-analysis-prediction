# Customer Churn Analysis & Prediction

## 📌 Project Overview

Customer churn is a major business challenge for subscription-based businesses. This project analyzes customer behavior to identify factors associated with customer churn and uses machine learning to predict customers who are likely to leave.

The project follows an end-to-end data analytics and machine learning workflow, including data preprocessing, exploratory data analysis, data visualization, feature analysis, Logistic Regression, Random Forest, model evaluation, and business recommendations.

## 🎯 Business Objective

The key objectives of this project are to:

- Analyze customer churn patterns and trends.
- Identify customer segments with higher churn rates.
- Understand the relationship between customer attributes and churn.
- Build machine learning models to predict customer churn.
- Compare model performance using classification metrics and ROC-AUC.
- Identify important factors influencing customer churn.
- Provide actionable recommendations to improve customer retention.

## 🛠️ Technologies & Tools

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- GitHub

## 📊 Exploratory Data Analysis

The project includes analysis of customer characteristics and their relationship with churn.

Key analyses include:

- Overall Customer Churn Rate
- Churn Rate by Contract Type
- Churn Rate by Senior Citizen Status
- Churn Rate by Partner Status
- Churn Rate by Dependents Status
- Monthly Charges Distribution: Churned vs Stayed Customers
- Total Charges Distribution: Churned vs Stayed Customers
- Feature Importance Analysis

## 🤖 Machine Learning

Two classification models were implemented:

### Logistic Regression

Logistic Regression was used as an interpretable baseline model for predicting customer churn.

The model achieved approximately **79.82% accuracy** on the test dataset.

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

### Random Forest

Random Forest was implemented as a tree-based classification model to capture nonlinear relationships between customer characteristics and churn.

Feature importance was analyzed to identify the variables that contributed most to churn prediction.

## 📈 Model Evaluation

Model performance was evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC

ROC-AUC comparison was used to evaluate the models' ability to distinguish between customers who are likely to churn and customers who are likely to stay.

## 🔍 Key Insights

The analysis revealed several important churn patterns:

- Senior citizens showed a substantially higher churn rate than non-senior citizens.
- Customers without partners had a higher churn rate than customers with partners.
- Customers without dependents showed a higher churn rate than customers with dependents.
- Monthly charges showed noticeable differences between churned and retained customers.
- Contract type was an important factor associated with customer churn.
- Feature importance analysis identified variables that were particularly useful for predicting customer churn.

## 💡 Business Recommendations

Based on the analysis, businesses can:

- Identify high-risk customer segments and target them with retention campaigns.
- Encourage customers to adopt longer-term contracts.
- Provide personalized offers to customers with higher monthly charges.
- Develop targeted retention strategies for vulnerable customer segments.
- Use churn prediction models to identify at-risk customers before they leave.
- Continuously monitor customer behavior and update retention strategies using data-driven insights.

## 📁 Project Structure

```text
customer-churn-analysis-prediction/
│
├── Customer_Churn_Analysis.ipynb
└── README.md
