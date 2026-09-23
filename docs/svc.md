# Scaling the ad purchase features

The [SVC notebook](../support%20vector%20classifier.ipynb) selects columns by position. Before splitting, check `X.columns.tolist()` and `Y.name`. The saved CSV puts age and estimated salary at positions 2 and 3, the purchase label at 4, and the appended gender indicator at 5. An extra index column shifts all four positions.

## Fit the scaler once

The original cell calls `fit_transform` twice. The second call replaces the training mean and variance with statistics from the test rows. In a working copy, replace the scaling cell with the same pattern used in [KNN](../K_N_N.ipynb).

```python
from sklearn.preprocessing import StandardScaler

sc_x = StandardScaler()
X_train = sc_x.fit_transform(x_train)
X_test = sc_x.transform(x_test)
```

Run both the RBF and linear model cells again. The final prediction example passes a tuple straight to the linear classifier. To check a raw row against the batch predictions, keep its column order and transform it first.

```python
row = x_test.iloc[[0]]
assert classifier.predict(sc_x.transform(row))[0] == Y_Pred[0]
```

For a CSV where `0` means no purchase, label the confusion matrix axes in the order `["not purchased", "purchased"]` when the matrix uses labels `[0, 1]`.
