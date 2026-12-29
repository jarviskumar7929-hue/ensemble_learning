# Ensemble Learning on the Iris Dataset

A practice notebook comparing stacking, bagging and boosting on the Iris dataset.

## Results

| Method | Model | Test accuracy |
|---|---|---|
| Stacking | Decision Tree + SVC + Logistic Regression | 96.7% |
| Bagging | Random Forest | 90.0% |
| Boosting | AdaBoost | 93.3% |
| Boosting | Gradient Boosting | 96.7% |
| Boosting | XGBoost | 93.3% |

Split: 80/20, stratified, `random_state=42`.

The test set has only 30 samples, so one prediction changes accuracy by about 3.3 points. These results do not show that any method is clearly better.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook Ensemble_Learning.ipynb
```

You can also open the notebook in Google Colab. Loading the dataset with seaborn needs an internet connection the first time.
