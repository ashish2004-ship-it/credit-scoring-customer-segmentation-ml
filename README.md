# Credit Scoring & Underwriting and Customer Segmentation using Machine Learning

## Project Overview

This project demonstrates the application of Machine Learning in FinTech, focusing on credit risk assessment, loan underwriting, customer segmentation, and personalized financial services. It uses Python and Scikit-learn to build predictive models that identify credit risk and analyze customer financial behavior. The project also applies K-Means Clustering to group customers based on their spending patterns, balances, payments, and credit usage to support personalized banking and financial product recommendations.

## Project Objectives

- Predict customer credit risk using Machine Learning.
- Develop a basic credit scoring and loan underwriting framework.
- Compare different classification models for risk prediction.
- Identify important financial factors influencing credit risk.
- Segment customers based on their financial behavior.
- Suggest personalized financial products and services for different customer groups.

## Technologies Used

- Python
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Machine Learning

## Project Modules

### 1. Credit Scoring & Underwriting

This module analyzes borrower information and predicts credit risk using classification models.

**Machine Learning Models:**
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

**Key Features:**
- Loan Duration
- Loan Amount
- Installment Percentage
- Age
- Existing Credits Count
- Dependents

**Key Activities:**
- Data loading and exploration
- Data preparation
- Model training and testing
- Credit risk prediction
- Model performance evaluation
- Decision Tree visualization
- Random Forest feature importance
- Probability-based underwriting decisions

### 2. Customer Segmentation & Personalization

This module groups credit card customers based on their financial activities and spending behavior using K-Means Clustering.

**Clustering Features:**
- Balance
- Purchases
- Cash Advance
- Credit Limit
- Payments
- Tenure

**Key Activities:**
- Customer data exploration
- Feature selection
- Data standardization using StandardScaler
- Optimal cluster selection using the Elbow Method
- K-Means Clustering
- Customer group profiling
- Personalized financial product recommendations

## Datasets

### German Credit Dataset
Used for credit scoring and loan underwriting.

Contains borrower-related information and a target variable representing credit risk.

### Credit Card Customer Dataset
Used for customer segmentation and personalization.

Contains customer balance, purchase, cash advance, credit limit, payment, and tenure information.

## Project Workflow

1. Import required Python libraries.
2. Load the credit and customer datasets.
3. Perform exploratory data analysis.
4. Prepare the data for Machine Learning.
5. Train credit risk classification models.
6. Evaluate model performance.
7. Analyze feature importance.
8. Apply probability-based underwriting logic.
9. Standardize customer financial data.
10. Apply K-Means Clustering.
11. Determine suitable clusters using the Elbow Method.
12. Profile customer groups.
13. Develop customer personalization strategies.

## Model Evaluation

Credit scoring models are evaluated using:

- Accuracy Score
- Classification Report
- Confusion Matrix
- ROC-AUC Score

Customer segmentation is analyzed using:

- Elbow Method
- Cluster Profiles
- Average Financial Behavior within Clusters

## Customer Personalization Examples

| Customer Segment | Suggested Strategy |
|---|---|
| High Spenders | Premium Credit Cards and Lifestyle Benefits |
| Cash Advance Heavy | Personal Loan or Debt Consolidation Offers |
| Low Activity | Customer Re-engagement and Small Credit Offers |
| Transactors | Cashback and Reward Credit Cards |

These are example strategies based on the project’s clustering framework.

## Project Files

- `Credit Scoring & Underwriting.ipynb` – Jupyter Notebook implementation
- `Credit Scoring & Underwriting.py` – Python source code
- `german_credit_data (1)(2).csv` – Credit risk dataset
- `CC GENERAL.csv` – Credit card customer segmentation dataset

## How to Run the Project

### Using Google Colab

1. Open Google Colab.
2. Upload the Jupyter Notebook.
3. Upload the required CSV datasets.
4. Update dataset file paths if necessary.
5. Run all cells sequentially.

### Using Python

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Run the Python file:

```bash
python "Credit Scoring & Underwriting.py"
```

Make sure both CSV datasets are available at the file paths specified in the script.

## Key Learning Outcomes

- Understanding Machine Learning applications in FinTech.
- Learning credit scoring and underwriting concepts.
- Building classification models for credit risk assessment.
- Evaluating predictive model performance.
- Applying unsupervised learning for customer segmentation.
- Understanding customer financial behavior.
- Developing data-driven personalization strategies.

## Author

Ashish Sali
MBA FinTech | Machine Learning | Financial Data Analytics

## Disclaimer

This project is developed for academic and educational purposes. Credit risk predictions and underwriting decisions are illustrative and should not be used as actual loan approval decisions without proper validation and regulatory compliance.
