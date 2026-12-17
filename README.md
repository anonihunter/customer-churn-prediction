# Customer Churn Prediction

A machine learning project that predicts whether a telecom customer is likely to discontinue their subscription using customer demographic, account, and service-related information.

The project explores data preprocessing, exploratory data analysis, feature engineering, model training, cross-validation, and model evaluation using Python and Scikit-learn.

## Project Overview

Customer churn is an important business problem for telecommunication companies. Identifying customers who are likely to leave can help businesses understand customer behaviour and develop retention strategies.

This project uses the Telco Customer Churn dataset to build and evaluate classification models that predict customer churn.

## Objectives

- Perform exploratory data analysis (EDA) to understand customer behaviour.
- Clean and preprocess raw customer data.
- Handle numerical and categorical features.
- Train and compare multiple classification models.
- Evaluate model performance using classification metrics.
- Save the trained machine learning pipeline for future predictions.

## Technologies Used

- **Language:** Python
- **Data Analysis:** Pandas
- **Data Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn
- **Model Serialization:** Pickle

## Dataset

The project uses the Telco Customer Churn dataset.

The dataset contains customer information such as:
- Customer tenure
- Monthly and total charges
- Internet and phone services
- Contract type
- Payment method
- Churn status

**Note:** The dataset is not included in this repository. Download the Telco Customer Churn CSV separately and place it inside the `data/` directory.

Expected filename:

`Telco-Customer-Churn.csv`

## Project Workflow

1. **Data Loading:** Load the customer churn dataset using Pandas.
2. **Data Cleaning:** Remove the customer ID column, handle missing values, and convert the target variable into numerical labels.
3. **Exploratory Data Analysis:** Explore numerical and categorical features using statistical summaries and visualizations.
4. **Preprocessing:** Apply StandardScaler to numerical features and OneHotEncoder to categorical features using ColumnTransformer.
5. **Train-Test Split:** Split the dataset into training and testing sets using stratified sampling.
6. **Model Training:** Train Decision Tree and Random Forest classifiers.
7. **Cross-Validation:** Compare models using Stratified K-Fold cross-validation.
8. **Evaluation:** Evaluate the selected model using accuracy, precision, recall, F1-score, confusion matrix, and ROC-AUC.
9. **Model Saving:** Save the trained preprocessing and prediction pipeline using Pickle.

## Models Evaluated

| Model | Accuracy (CV) | F1-score (CV) | ROC-AUC (CV) |
|---|---:|---:|---:|
| Decision Tree | 75.99% | 57.16% | 71.01% |
| Random Forest | 79.20% | 54.96% | 82.89% |

Random Forest achieved better cross-validation accuracy and ROC-AUC, while Decision Tree achieved a better F1-score and recall.

Random Forest was selected for final evaluation.

## Final Model Performance

**Random Forest Classifier**

| Metric | Test Score |
|---|---:|
| Accuracy | 79.70% |
| Precision (Churn) | 65% |
| Recall (Churn) | 50% |
| F1-score (Churn) | 57% |

The model identifies approximately half of the actual churn customers. This indicates that there is room for improvement, particularly in detecting customers who are likely to leave.

## Project Structure

```text
customer-churn-prediction/
│
├── customer_churn_prediction.py
├── requirements.txt
├── Readme.md
├── .gitignore
│
└── data/
    └── Telco-Customer-Churn.csv
```

The `data/` directory and serialized model files are excluded from version control.

## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/anonihunter/customer-churn-prediction.git
```

### 2. Navigate to the project directory

```bash
cd customer-churn-prediction
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Download the Telco Customer Churn CSV and place it inside the `data/` directory.

Ensure that the filename and dataset path match the `DATA_PATH` variable in the Python script.

### 5. Run the project

```bash
python customer_churn_prediction.py
```

## Future Improvements

- Experiment with hyperparameter tuning.
- Improve churn detection using classification threshold optimization.
- Explore additional classification algorithms.
- Improve recall while maintaining a reasonable precision.
- Build an interactive prediction interface.

## Learning Outcomes

Through this project, I gained practical experience with:

- Data cleaning and preprocessing.
- Exploratory data analysis and visualization.
- Encoding categorical variables.
- Building Scikit-learn pipelines.
- Classification algorithms and cross-validation.
- Evaluating models on imbalanced datasets.
- Saving and loading machine learning models.

---

**Author:** Abhishek Kumar

**GitHub:** [@anonihunter](https://github.com/anonihunter)
