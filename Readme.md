```md
# NovaGen Labs Health Risk Prediction

## Overview

This repository contains machine learning models developed using the **NovaGen Research Labs** health dataset. The objective is to classify individuals as either **healthy** or **at higher health risk** based on a set of health-related features.

The dataset consists of **9,800 unique participant records** collected from multiple observational studies. Each record represents an independent participant and includes a combination of numerical and categorical health indicators.

Since the dataset was already largely **preprocessed and encoded**, this project focuses exclusively on machine learning model development and evaluation. It does not include exploratory data analysis (EDA), data cleaning, feature engineering, or preprocessing.

## Models Implemented

- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier
- Support Vector Classifier (SVC)
- Naive Bayes

## Project Workflow

1. Load the preprocessed dataset.
2. Split the data into training and testing sets.
3. Train multiple machine learning models.
4. Perform hyperparameter tuning using GridSearchCV where applicable.
5. Evaluate model performance using classification metrics.
6. Compare the performance of different models.

## Model Performance

| Model | Training Accuracy (%) | Testing Accuracy (%) | Remarks |
|-------|----------------------:|---------------------:|---------|
| Logistic Regression | 81.51 | 82.25 | Good generalization |
| Naive Bayes | 81.14 | 82.09 | Good generalization |
| K-Nearest Neighbors (Default) | 93.46 | 85.64 | Slight overfitting |
| KNN (After GridSearchCV) | 91.97 | 88.48 | Reduced overfitting by tuning `n_neighbors` |
| Decision Tree (Default) | 100.00 | 88.69 | Severe overfitting |
| Decision Tree (Pre-Pruning) | 92.77 | 89.84 | Reduced overfitting |
| Decision Tree (Post-Pruning) | 94.58 | 92.14 | Best Decision Tree performance |
| Support Vector Classifier (SVC) | 95.05 | 93.35 | Best overall model with excellent generalization |

## Evaluation Metrics

The models were evaluated using the following metric:

- Accuracy

## Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Purpose

The primary goal of this repository is to demonstrate the implementation, tuning, evaluation, and comparison of supervised machine learning classification models using a prepared healthcare dataset. This project serves as a practical machine learning implementation rather than a complete end-to-end data science pipeline.

## Repository Contents

- Machine learning model implementations
- Model evaluation and comparison
- Hyperparameter tuning using GridSearchCV
- Jupyter notebooks containing the complete workflow

## License

This project is intended for educational and portfolio purposes.
```
