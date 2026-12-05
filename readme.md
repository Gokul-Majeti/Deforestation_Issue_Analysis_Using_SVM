# Deforestation Prediction Using Support Vector Regression (SVR)

## Overview

This project predicts **Forest Loss Area (km²)** using environmental and socioeconomic factors with **Support Vector Regression (SVR)**.

The workflow includes:

- Data preprocessing
- Exploratory Data Analysis (EDA)
- Feature encoding and scaling
- SVR model training
- Hyperparameter tuning using GridSearchCV
- Model evaluation
- Feature importance analysis
- Visualization of results

---

## How to Run

### 1. Clone the Repository

```bash
git clone <repository-url>
cd <repository-folder>
```

### 2. Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 3. Add Dataset

Place the dataset file in the project directory.

Example:

```bash
dataset.csv
```

Update the dataset path in the notebook/script if necessary.

### 4. Run the Notebook

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open:

```text
deforestation_prediction.ipynb
```

Run all cells sequentially.

---

## Methodology

### Data Preprocessing

- Remove missing values
- Reset indices
- One-hot encode country names
- Train-test split
- Feature scaling using StandardScaler

### Model Training

The following SVR kernels are evaluated:

- Linear
- RBF
- Polynomial

### Hyperparameter Tuning

GridSearchCV with 5-Fold Cross Validation is used to find the best:

- Kernel
- C
- Gamma
- Epsilon

Evaluation Metric:

```text
Root Mean Squared Error (RMSE)
```

---

## Visualizations

### 1. Correlation Heatmap

Shows relationships between numerical variables.

Output:

```text
1_correlation_heatmap.png
```

### 2. Actual vs Predicted Forest Loss

Compares model predictions against actual values.

Output:

```text
2_actual_vs_predicted.png
```

### 3. Feature Importance

Displays the contribution of each feature using Linear SVR coefficients.

Output:

```text
3_feature_importance.png
```

### 4. Average Forest Loss by Country

Shows mean annual forest loss for each country.

Output:

```text
4_country_forest_loss.png
```

---

## Feature Importance Analysis

The project evaluates feature importance using:

### Linear SVR Coefficients

Measures:

- Direction of impact
- Relative feature influence

### Permutation Importance

Measures:

- Contribution of each feature to prediction accuracy
- Model dependence on each feature

---

## Evaluation Metrics

The model is evaluated using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score

---

## Output

Example:

```text
Best Hyperparameters:
{
    'kernel': 'rbf',
    'C': 10,
    'gamma': 0.01,
    'epsilon': 0.1
}
```

Generated outputs:

- Model evaluation metrics
- Feature importance tables
- Prediction visualizations
- Saved chart images
