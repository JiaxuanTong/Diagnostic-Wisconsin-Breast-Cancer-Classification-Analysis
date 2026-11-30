# Wisconsin Breast Cancer Classification Model Analysis

## Project Overview

This project explores the relationship between breast cancer cell characteristics and tumour diagnosis. Machine learning models are trained to classify tumours as benign or malignant based on numerical features.

## Dataset

The Breast Cancer Wisconsin (Diagnostic) Dataset is obtained from the UCI Machine Learning Repository.

- 569 samples
- 30 numerical features
- Two classes: Benign and Malignant

Dataset source: https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

## Project Workflow

1. Select a Dataset

2. Download, Prepare, and Clean the Dataset

3. Perform Exploratory Analysis

4. Train and Evaluate a Baseline Model

5. Reflect on Model Performance

6. Improve the Model Through Optimization

## Model Performance

| Model | Features | Test Accuracy |
|---|---:|---:|
| Baseline Logistic Regression | 30 | 99.12% |
| Logistic Regression with Feature Selection | 10 | 95.61% |
| Logistic Regression with Hyperparameter Tuning | 10 | 97.37% |
| Support Vector Classifier (SVC) | 10 | 93.86% |

## Key Findings

- Several features show noticeable differences between benign and malignant cases.
- Feature selection reduced the number of features but decreased model performance.
- Hyperparameter tuning improved the performance of the feature-selected model.
- The original logistic regression model achieved the highest accuracy on the test set.

## Technologies

- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- UCI ML Repository

## How to Run

Open the Jupyter Notebook in Google Colab and run all cells. The dataset is imported directly from the UCI Machine Learning Repository using `ucimlrepo`.

## Disclaimer

This project is intended for educational and machine learning research purposes only, not for clinical diagnosis.
