# Comparative Study of Linear Classification Models

## Overview
A comparative study of 4 classification algorithms across 2 datasets, 
evaluating performance using accuracy, precision, recall, and F1-score.

## Datasets
- **Iris** — 150 samples, 4 features, 3 classes
- **Breast Cancer (Wisconsin)** — 569 samples, 30 features, 2 classes

## Models Compared
- Perceptron
- SVM (Polynomial Kernel)
- SVM (RBF Kernel)
- Logistic Regression (with GridSearchCV tuning)

## Results

### Iris Dataset
| Model | Test Accuracy |
|-------|--------------|
| Perceptron | 0.93 |
| SVM Poly | 0.96 |
| SVM RBF | 0.96 |
| Logistic Regression | 0.95|

### Breast Cancer Dataset
| Model | Test Accuracy |
|-------|--------------|
| Perceptron | 0.97 |
| SVM Poly | 0.98 |
| SVM RBF | 0.98 |
| Logistic Regression | 0.95 |

## Tools & Libraries
- Python, scikit-learn, pandas, matplotlib
- Pipeline, GridSearchCV, StandardScaler

## Key Findings
- SVM RBF and Logistic Regression performed best overall
- GridSearchCV found optimal C=1.0 with liblinear solver for Breast Cancer
- All models showed strong performance on both datasets