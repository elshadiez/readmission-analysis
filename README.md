# Readmission analysis

**Question:** when a patient with diabetes leaves hospital, can we predict whether they will be back within 30 days, and which machine learning model predicts it best?

## Data

[UCI Diabetes 130-US Hospitals, 1999 to 2008](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008): 101,766 hospital stays. After cleaning, 69,970 patients remain and 9.0% of them were readmitted within 30 days.

## Files

| File | What it is |
|---|---|
| `Readmission_Analysis.ipynb-2` | First look at the data |
| `readmission_models.ipynb` | Cleaning, charts and the model comparison |
| `diabetic_data.csv` | The data |
| `IDS_mapping.csv` | What the `_id` codes mean |

## What was cleaned and why

- Kept each patient's first stay only, so nobody is in both the training and the test data.
- Removed patients who died or went to hospice, because they could not be readmitted.
- Left out `weight` (97% missing) and `payer_code` (40% missing, about billing).

## Results

Scores on 13,994 test patients the models had never seen:

| Model | Accuracy | ROC AUC | Readmissions found in the top 20% by risk |
|---|---|---|---|
| Random forest | 91.0% | 0.653 | 39% |
| Gradient boosting | 91.0% | 0.652 | 39% |
| Logistic regression | 91.0% | 0.647 | 37% |
| Decision tree | 91.0% | 0.634 | 34% |
| Baseline (always "not readmitted") | 91.0% | 0.500 | – |

Random forest came first, but its lead over gradient boosting and logistic regression is too small to call. Accuracy is the same for every model because most patients are not readmitted, so ROC AUC is the fairer measure: 0.5 is guessing and 1.0 is perfect.

## Limits

The data is old and covers only patients with diabetes. Some readmissions may be planned transfers. The results show links, not causes.

## Run it

```
pip install -r requirements.txt
jupyter notebook readmission_models.ipynb
```

Then choose **Restart** and **Run All**.
