# Credit Card Default: Calibrated and Fairness-Audited Early Warning Model

Predicts which credit card customers are likely to default next month (29,965 customers after cleaning, Taiwan, 2005).

## Results (test set)
| Measure | Value |
|---|---|
| ROC-AUC | 0.790 (95% CI 0.776 to 0.803) |
| PR-AUC | 0.565 (base rate 0.221) |
| Default rate in top 10% of scores | 70.3% |
| Defaulters captured in top 30% | 63.6% |

![Default rate by late months](images/04_rate_MONTHS_LATE.png)
![Reliability diagram](images/09_calibration.png)

## Folders
- `notebook/` analysis with outputs
- `data/` dataset
- `images/` figures
- `results/` tables as CSV and JSON
- `report/` Word report
- `presentation/` slides

## Run
    pip install -r requirements.txt
    jupyter notebook notebook/capstone_credit_default.ipynb

## Limitations
Old, single-market data; existing card holders only; random (not time-based) split; assumed cost ratio. For learning and decision support, not automated decisions.

## Data
Yeh, I. (2009). Default of Credit Card Clients. UCI Machine Learning Repository. https://doi.org/10.24432/C55S3H (CC BY 4.0). Column renaming and cleaning are done in the notebook.
