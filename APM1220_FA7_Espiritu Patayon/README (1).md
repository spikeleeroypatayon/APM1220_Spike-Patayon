# Bank Marketing Classification Analysis

## Overview

This assessment explores binary classification using the UCI Bank Marketing Dataset. The objective is to predict whether a client of a Portuguese banking institution will subscribe to a term deposit based on demographic characteristics, marketing interactions, and economic indicators.

The analysis uses **Binary Logistic Regression** as the primary model and a **Classification and Regression Tree (CART)** as an alternative classifier. It also includes a conceptual discussion of neural networks for classification.

## Dataset

- **Source:** [UCI Machine Learning Repository – Bank Marketing Dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing)
- **Required file:** `bank-additional-full.csv`
- **Observations:** 41,188
- **Variables:** 21
- **Target variable:** `y` (`yes` = 1, `no` = 0)
- **Selected predictors:** `age`, `campaign`, `previous`, `euribor3m`, `job`, `housing`, and `contact`

The `duration` variable is excluded to prevent information leakage because call duration is only known after the marketing call. The original chronological order is preserved, with the first 70% of observations used for training and the final 30% used for testing. Data-dependent preprocessing is fitted on the training data only.

## Assessment Coverage

1. Data Exploration and Preparation
2. Binary Logistic Regression
3. Statistical Inference and Interpretation
4. Model Checking and Diagnostics
5. Classification Performance
6. Alternative Classifier: CART
7. Neural Networks: Conceptual Discussion
8. Reporting and Reproducibility

Model performance is evaluated using confusion matrices, accuracy, sensitivity, specificity, misclassification rate, and ROC-AUC.

## Requirements

- Python 3
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- statsmodels
- scikit-learn

Install the required libraries:

```bash
pip install notebook pandas numpy matplotlib seaborn scipy statsmodels scikit-learn
```

## How to Reproduce the Analysis

1. Clone or download this GitHub repository and open its directory.
2. Download `bank-additional-full.csv` from the UCI dataset source and place it in the same directory as the analysis notebook. The CSV uses a semicolon (`;`) delimiter.
3. Install the required Python libraries using the command above.
4. Launch Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the assessment notebook and run all cells in order, from data preparation through the comparison of classifiers.
6. Review the generated statistical results, diagnostic plots, confusion matrices, and model performance comparison.

Both classifiers use the same chronological training and testing partitions. Classification thresholds are selected using training data only. The neural network section is conceptual and does not require model implementation.

## Reference

Moro, S., Rita, P., & Cortez, P. (2014). *Bank Marketing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5K306
