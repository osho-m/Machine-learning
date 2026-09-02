# Reading the regression plots

[Simple linear regression](../Simple%20linear%20regression.ipynb) uses only the first 100 rows of `USA_Housing.csv`. With `test_size=0.7`, 30 of those rows train the model and 70 test it. The horizontal axis in the final plot is `Area Population`, even though its caption says “actual”. The dots show observed prices and the line shows fitted prices.

[Multiple linear regression](../multiple%20linear%20regression.ipynb) sets `train_size=0.7` instead. The early scatter plot shows city fuel consumption alone, but the model fits every column left after the `drop` call. Use `list(zip(X.columns, model.coef_))` to pair each coefficient with its feature.

## Compare predictions with observations

The multiple regression notebook already plots actual against predicted emissions. To get the same view for housing, run this after the prediction cell in the simple regression notebook.

```python
low = min(y_test.min(), y_predict.min())
high = max(y_test.max(), y_predict.max())
plt.scatter(y_test, y_predict)
plt.plot([low, high], [low, high], "k--")
plt.xlabel("Observed price")
plt.ylabel("Predicted price")
plt.show()
```

Points above the dashed line are overestimates. Points below it are underestimates.
