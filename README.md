Project Overview

This project performs Exploratory Data Analysis (EDA) on two popular Kaggle datasets:

Titanic Dataset – Survival prediction (Classification)

Students Performance Dataset – Academic score analysis (Regression)

The goal is to understand the structure, data types, quality, and machine learning suitability of both datasets using Python and Pandas in Google Colab.
Tools & Technologies Used

Python 🐍

Pandas

Google Colab

Kaggle Datasets
Datasets Used
1. Titanic Dataset

File name: titanic.csv

Target variable: Survived

Problem type: Binary Classification

2. Students Performance Dataset

File name: StudentsPerformance.csv
Step 1: Open Google Colab

Go to:
👉 https://colab.research.google.com

Click New Notebook
Click the Files icon (📁) on the left panel

Click Upload

Upload:

titanic.csv

StudentsPerformance.csv
Step 3: Run the Python Program

Execute the provided Python code cells step by step

The program performs:

Data loading

Structure inspection

Feature type identification

Data quality analysis
Analysis Performed
✔ Dataset Inspection

Displayed first and last few records

Checked column names and structure

✔ Feature Identification

Numerical

Categorical

Ordinal

Binary

✔ Data Understanding

df.info() for data types and missing values

df.describe() for statistical summary

✔ Categorical Analysis
Checked unique values in categorical columns

✔ Machine Learning Suitability

Identified target and input features

Analyzed dataset size

Determined problem type (classification/regression)
Dataset Size & Suitability
Dataset	Rows	Columns	ML Suitability
Titanic	~891	12	Classification
Students Performance	1000	8	Regression

Both datasets are suitable for machine learning models after preprocessing.
Data Quality Observations
Titanic Dataset

Missing values in Age, Cabin, and Embarked

Cabin has excessive missing data

Class imbalance in Survived

Requires data cleaning and encoding

Students Performance Dataset

No missing values

Clean and balanced dataset

Requires categorical encoding
Conclusion

Titanic dataset is suitable for classification models

Students dataset is suitable for regression models

Exploratory Data Analysis helps identify:

Data issues

Feature types

Preprocessing needs before ML modeling

Target variable: math score

Problem type: Regression
