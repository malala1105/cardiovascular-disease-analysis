# Cardiovascular Disease Analysis & Predictive Modeling

An exploratory data analysis and machine learning project focused on identifying statistical patterns and evaluating classification models using cardiovascular disease data.

## Project Overview

This project investigates the relationships between demographic, clinical, and lifestyle factors and the presence of cardiovascular disease.

It combines exploratory data analysis, statistical hypothesis testing, feature engineering, and machine learning to better understand the dataset and compare predictive models.

## Project Objectives

- Explore and understand cardiovascular disease data.
- Perform data cleaning and preprocessing.
- Analyze relationships between variables using statistical methods.
- Engineer relevant features.
- Train and compare machine learning classification models.
- Evaluate model performance using multiple metrics.

## Dataset

**Source:** [Cardiovascular Disease Dataset – Kaggle](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset)

The original dataset contains 70,000 records and 12 columns, including an identifier, 11 input features, and a binary target variable.

The features cover:
- Demographic information.
- Medical examination measurements.
- Lifestyle-related information.

**Target variable:** `cardio`

## Methodology

### 1. Exploratory Data Analysis
- Dataset overview and descriptive statistics.
- Distribution analysis.
- Exploration of relationships between variables.

### 2. Data Preprocessing
- Data quality checks.
- Detection and treatment of implausible values.
- Feature preparation.

### 3. Feature Engineering
- Conversion of age from days to years.
- BMI calculation.

### 4. Statistical Analysis
- Chi-square tests.
- Welch's t-tests.
- Cramér's V and effect size analysis.

### 5. Machine Learning

The following classification algorithms are evaluated:

- Logistic Regression
- Random Forest
- HistGradientBoostingClassifier

### 6. Model Evaluation

Models are assessed using:
- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Stratified cross-validation

## Technologies Used

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Statistical Analysis:** SciPy
- **Machine Learning:** Scikit-learn
- **Environment:** Jupyter Notebook

## Repository Structure

```text
cardiovascular-disease-analysis/
│
├── README.md
├── cardiovascular_disease_analysis.ipynb
├── requirements.txt
├── .gitignore
│
└── data/
    └── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/cardiovascular-disease-analysis.git
cd cardiovascular-disease-analysis
```

2. Install the dependencies:

```bash
pip install -r requirements.txt
```

3. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset).

4. Place the CSV file in the `data/` directory using the following filename:

```text
data/cardio_train.csv
```

5. Open the Jupyter Notebook and run the cells.

## Project Scope and Limitations

This is an academic data analysis and machine learning project. The models are developed for exploratory and educational purposes only. They are not clinically validated and must not be used for medical diagnosis or treatment decisions.

## Author

**Iangotiana Noro Malala Andrianoelisoa**  
AI & Big Data Student | Aspiring Data Analyst & Data Scientist

