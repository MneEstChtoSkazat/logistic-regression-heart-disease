# Heart Disease Prediction — Logistic Regression

## Overview

This project focuses on building a machine learning classification model to predict the presence of heart disease based on patients' medical and physical characteristics.

The main goal is to explore the dataset, perform exploratory data analysis (EDA), train a Logistic Regression model, and evaluate its performance using classification metrics and diagnostic curves.

## Dataset

The dataset contains **303 observations** and **14 columns**:
- 13 input features describing patients' characteristics.
- 1 target variable indicating the presence of heart disease.

The target variable:
- `0` — no heart disease
- `1` — heart disease present

### Features

| Feature | Description |
|---|---|
| age | Age |
| sex | Sex |
| cp | Chest pain type |
| trestbps | Resting blood pressure |
| chol | Serum cholesterol level |
| fbs | Fasting blood sugar |
| restecg | Resting electrocardiographic results |
| thalach | Maximum heart rate achieved |
| exang | Exercise-induced angina |
| oldpeak | ST depression induced by exercise |
| slope | Slope of the peak exercise ST segment |
| ca | Number of major vessels |
| thal | Thalassemia |

## Project Workflow

### 1. Exploratory Data Analysis
- Dataset structure and statistical summary.
- Missing value inspection.
- Target class distribution.
- Pairplot visualization.
- Correlation heatmap.

### 2. Data Preprocessing
- Separation of features (`X`) and target (`y`).
- Train-test split (90% training, 10% testing).
- Feature scaling using `StandardScaler`.

### 3. Model Training
- Logistic Regression with `LogisticRegressionCV`.
- Cross-validation for selecting the regularization parameter `C`.
- Analysis and visualization of model coefficients.

### 4. Model Evaluation
The model was evaluated using:
- Confusion Matrix.
- Classification Report.
- Precision-Recall Curve.
- ROC Curve.

## Results

The model achieved the following results on the test set:

| Metric | Score |
|---|---:|
| Accuracy | 0.84 |
| Precision (class 1) | 0.82 |
| Recall (class 1) | 0.88 |
| F1-score (class 1) | 0.85 |

**Selected regularization parameter:**
- `C = 0.0464`

The confusion matrix:

| | Predicted 0 | Predicted 1 |
|---|---:|---:|
| Actual 0 | 12 | 3 |
| Actual 1 | 2 | 14 |

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Repository Structure

```text
.
├── DATA/
│   └── heart.csv
├── notebooks/
│   └── 03-Logistic-Regression-Project-Exercise-Solution.ipynb
├── README.md
└── .gitignore
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/MneEstChtoSkazat/logistic-regression-heart-disease.git
```

2. Install dependencies:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

3. Make sure the dataset is located in the `DATA/` directory.

4. Open the notebook:

```bash
jupyter notebook
```

## Disclaimer

This project is intended for educational purposes only. The model is not a medical diagnostic tool and must not be used to make clinical decisions.
