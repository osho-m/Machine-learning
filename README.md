# Machine-learning

Classic scikit-learn algorithms, one notebook each.

| Notebook | Algorithm | Data |
| --- | --- | --- |
| [Simple linear regression](Simple%20linear%20regression.ipynb) | Linear regression | `USA_Housing.csv` |
| [Multiple linear regression](multiple%20linear%20regression.ipynb) | Linear regression, several features | `FuelConsumption.csv` |
| [Logistic regression](Logistic%20Regression.ipynb) | Logistic regression | `titanic.csv` |
| [K-nearest neighbours](K_N_N.ipynb) | KNN with feature scaling | `diabetes.csv` |
| [Decision tree](Decison%20tree.ipynb) | Decision tree classifier | scikit-learn breast cancer dataset |
| [Support vector classifier](support%20vector%20classifier.ipynb) | SVC with feature scaling | `Social_Network_Ads.csv` |

Saved outputs are visible on GitHub. The CSV files are not included in this repo, so add them next to the notebooks to re-run.

Requirements: Python, pandas, NumPy, scikit-learn, Matplotlib, seaborn.

## Quickstart

Create a disposable environment, install the dependencies, and launch the notebooks from the repository root:

```bash
python -m venv .venv
# Activate .venv, then:
python -m pip install jupyterlab pandas numpy scikit-learn matplotlib seaborn
jupyter lab
```

Open one notebook, select the environment's Python kernel, and run its cells from top to bottom.

## Working with the examples

The notebooks follow a familiar scikit-learn sequence: load a dataset, inspect or prepare features, split train and test data, fit a model, and review predictions and metrics. For the classification notebooks, look for confusion matrices, accuracy, F1, or classification reports. The regression notebooks calculate predicted values and use metrics such as mean squared error, mean absolute error, or R².

Some examples scale features before fitting KNN or support-vector classifiers. Re-run the preprocessing cells before model cells so training and prediction use the same transformation.

## Data and reproducibility

The CSV names in the table are loaded as relative paths, so keep each file next to its notebook unless you update the corresponding `read_csv` call. The decision-tree example differs by loading scikit-learn's built-in breast-cancer dataset.

Several notebooks use a train/test split without a fixed random seed. Metrics and plots can therefore differ between runs even with the same data. Record the dataset version, package versions, and any split settings when comparing results.

## Use these as learning examples

These notebooks are compact demonstrations of classic algorithms, not deployment-ready models. Validate data quality, feature handling, fairness, and performance independently before adapting an example to a real decision. In particular, do not treat the breast-cancer classifier or social-network-ad predictions as medical, hiring, credit, or other high-impact guidance.
