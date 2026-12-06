# Classifying-Breast-Tumors-with-k-Nearest-Neighbours-KNN-
# Breast Cancer Classification Using KNN

## Overview

This project implements a K-Nearest Neighbors (KNN) classifier to distinguish between malignant and benign breast tumors using the Breast Cancer Wisconsin Diagnostic dataset.

The project explores the importance of feature scaling in distance-based algorithms and uses cross-validation to identify an appropriate number of neighbors.

## Dataset

- Dataset: Breast Cancer Wisconsin (Diagnostic)
- Source: Scikit-learn built-in dataset
- Samples: 569
- Features: 30 numerical features
- Classes: Malignant and Benign

## Methodology

1. Dataset loading and exploratory data analysis
2. Train-test split (75:25)
3. Feature standardisation using StandardScaler
4. KNN classification with k = 5
5. Comparison of scaled and unscaled features
6. Hyperparameter selection using 5-fold cross-validation
7. Final model evaluation

## Evaluation Metrics

- Accuracy
- Confusion Matrix
- Sensitivity (Malignant class)
- Specificity

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## How to Run

Clone the repository:

```bash
git clone https://github.com/rabiabaig22/knn-breast-cancer-classification.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook and open `KNN_Lab.ipynb`.

## Note

This project is an educational machine learning exercise. It is not intended for clinical diagnosis or medical decision-making.
