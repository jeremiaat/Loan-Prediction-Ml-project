# Loan Eligibility Prediction Project

A comprehensive data science project that analyzes loan application data to predict whether a loan should be approved for an individual. This project demonstrates the complete data science workflow from exploratory data analysis to model building and evaluation.

## 👥 Collaborators

1. **Akhil Shekkari** (UID: 121322784)
2. **Anirudh Jayaprakash** (UID: 120622342)

## 📋 Table of Contents

- [Introduction](#introduction)
- [Motivation](#motivation)
- [Dataset](#dataset)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Key Features](#key-features)
- [Results](#results)
- [Installation](#installation)
- [Usage](#usage)
- [References](#references)

## 🎯 Introduction

This project aims to analyze loan application data to predict whether a loan should be approved for an individual. When a customer applies for a loan, companies use statistical models to evaluate the likelihood of repayment. The decision-making process involves assessing various complex factors and conducting detailed statistical analysis and modeling to estimate the repayment probabilities for each applicant.

## 💡 Motivation

### Risk Management
Predicting whether a loan should be approved helps in managing financial risk. By accurately assessing the likelihood of repayment, the company can minimize the risk of defaults, which can have significant financial implications.

### Profitability
Effective loan approval processes directly impact the profitability of the lending institution. By approving loans to individuals who are likely to repay, the company can ensure a steady stream of revenue from interest payments while avoiding losses from bad debts.

### Customer Satisfaction
A streamlined and accurate loan approval process enhances customer satisfaction. Applicants receive quicker decisions, and those who are eligible for loans are more likely to be approved, leading to a better customer experience.

### How Data Science Helps
- **Data Analysis:** Data science techniques allow for the analysis of large volumes of loan application data to identify patterns and trends. This helps in understanding the factors that influence loan repayment and default.
- **Predictive Modeling:** Machine learning algorithms are used to build predictive models that estimate the likelihood of loan approval based on historical data. These models can be trained on labeled data to learn the patterns associated with approved and rejected loans.

## 📊 Dataset

- **Source:** [Kaggle - Loan Eligibility Dataset](https://www.kaggle.com/datasets/sidd1996/loan-eligibility)
- **Initial Size:** 111,107 records
- **After Cleaning:** 88,910 records (22,197 duplicates removed)
- **Target Variable:** Loan Status (Loan Given / Loan Refused)

## 📁 Project Structure

```
DS-project-main/
│
├── README.md              # Project documentation
├── tutorial.ipynb         # Main Jupyter notebook with complete analysis
├── tutorial.html          # HTML export of the notebook
└── data.csv              # Dataset (not included in repo)
```

## 🔬 Methodology

### 1. Data Cleaning
- Removed duplicate entries based on Loan ID
- Identified and handled missing values using various imputation techniques:
  - Median/Mean imputation
  - Advanced methods like SoftImpute for more accurate imputation
- Identified and treated outliers in key features (Annual Income, Credit Score, Current Loan Amount)

### 2. Exploratory Data Analysis (EDA)
- Analyzed distribution of target variable (class imbalance identified)
- Calculated descriptive statistics for numerical features
- Computed frequency distributions for categorical features
- Visualized data patterns and relationships using matplotlib and seaborn

### 3. Data Preprocessing
- **Categorical Encoding:** One-hot encoding for categorical variables
- **Scaling:** Standardization of numerical features (zero mean, unit variance)
- **Target Binarization:** Converted Loan Status to binary format
- **Outlier Treatment:** Capped extreme values (e.g., 99th percentile) to reduce their impact

### 4. Model Building
- **Train-Test Split:** 80-20 split with random state for reproducibility
- **Hyperparameter Tuning:** GridSearchCV with 5-fold cross-validation
- **Models Implemented:**
  1. **Logistic Regression** - Baseline linear model
  2. **XGBoost** - Gradient boosting ensemble method

### 5. Model Evaluation
- ROC-AUC Score
- ROC Curve visualization
- Classification metrics (accuracy, F1-score)

## ✨ Key Features

- Comprehensive data cleaning and preprocessing pipeline
- Advanced imputation techniques (SoftImpute)
- Outlier detection and treatment using IQR method
- Feature engineering and encoding
- Hyperparameter optimization using GridSearchCV
- Model comparison between linear and non-linear approaches
- Visualizations for EDA and model evaluation

## 📈 Results

### Logistic Regression
- **Best Parameters:**
  - Penalty: L1
  - C: 0.01
  - Solver: liblinear
  - Max Iterations: 100
- **ROC-AUC Score:** 0.674
- **Performance:** Moderate ability to distinguish between classes. Limited by linear nature in capturing complex relationships.

### XGBoost
- **Best Parameters:**
  - Colsample by tree: 0.8
  - Learning rate: 0.1
  - Max depth: 5
  - N estimators: 100
  - Subsample: 1.0
- **ROC-AUC Score:** 0.756
- **Performance:** Significant improvement over Logistic Regression. Better at capturing non-linear patterns and feature interactions.

### Conclusion
XGBoost outperforms Logistic Regression with a higher AUC (0.756 vs 0.674), demonstrating its suitability for datasets requiring the capture of non-linear relationships and interactions. While more computationally intensive, XGBoost provides better predictive performance for loan eligibility prediction.

## 🛠️ Installation

### Prerequisites
- Python 3.7+
- Jupyter Notebook

### Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost fancyimpute
```

Or install from requirements (if available):

```bash
pip install -r requirements.txt
```

### Libraries Used
- `pandas` - Data manipulation and analysis
- `numpy` - Numerical computing
- `matplotlib` - Data visualization
- `seaborn` - Statistical data visualization
- `scikit-learn` - Machine learning algorithms and utilities
- `xgboost` - Gradient boosting framework
- `fancyimpute` - Advanced imputation techniques

## 🚀 Usage

1. **Clone the repository** (or download the project files)

2. **Download the dataset:**
   - Visit [Kaggle Dataset](https://www.kaggle.com/datasets/sidd1996/loan-eligibility)
   - Download `data.csv` and place it in the project directory

3. **Open the notebook:**
   ```bash
   jupyter notebook tutorial.ipynb
   ```

4. **Run all cells:**
   - The notebook is designed to run sequentially
   - All cells have been executed and contain outputs

5. **View HTML version:**
   - Open `tutorial.html` in any web browser for a static view

## 📚 References

1. [IEOM Society - Loan Eligibility Prediction Research](https://ieomsociety.org/proceedings/2022orlando/328.pdf)
2. [IEEE - Machine Learning for Loan Approval](https://ieeexplore.ieee.org/document/10073318)
3. [SciTePress - Loan Prediction Models](https://www.scitepress.org/Papers/2024/128282/128282.pdf)
4. [IJNRD - Loan Eligibility Analysis](https://www.ijnrd.org/papers/IJNRD2407179.pdf)

## 📝 Summary

This project demonstrates a complete data science workflow for loan eligibility prediction:

1. **Data Cleaning:** Identified and removed duplicates, handled missing values, and treated outliers
2. **EDA:** Analyzed data distributions, relationships, and patterns
3. **Preprocessing:** Encoded categorical variables, scaled features, and prepared data for modeling
4. **Modeling:** Built and compared Logistic Regression and XGBoost models
5. **Evaluation:** Assessed model performance using ROC-AUC and visualization techniques

The project successfully identifies XGBoost as the superior model for this classification task, achieving a ROC-AUC score of 0.756, which demonstrates good predictive capability for loan approval decisions.

---

**Note:** This project is for educational and research purposes. The models and results should not be used for actual loan approval decisions without proper validation and regulatory compliance.
