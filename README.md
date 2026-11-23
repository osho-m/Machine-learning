# Machine-learning

To start without a CSV, open the [decision tree notebook](Decison%20tree.ipynb). It loads the feature names and labels from scikit-learn and limits the tree to five levels of splits.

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

## Reading the results

The decision tree's report spells both labels by hand. To check the class order against the dataset, run this after the prediction cells.

```python
from sklearn.metrics import classification_report

print(classification_report(y_test, predictions, labels=model.classes_,
                            target_names=data["target_names"][model.classes_]))
```

For the other examples, see [how the two regression splits differ](docs/regression.md) and [how to keep the SVC test set on the training scale](docs/svc.md).

## Data and reproducibility

The CSV names in the table are loaded as relative paths, so keep each file next to its notebook unless you update the corresponding `read_csv` call. The decision-tree example differs by loading scikit-learn's built-in breast-cancer dataset.

Several notebooks use a train/test split without a fixed random seed. Metrics and plots can therefore differ between runs even with the same data. Record the dataset version, package versions, and any split settings when comparing results.

## Choosing a value for k

The KNN notebook checks several neighbour counts against the same test set. If you use the plot to pick a value for k, the best score can be optimistic. Try choosing k by cross-validation on the training data, then score the chosen model once on the held-out test set.
