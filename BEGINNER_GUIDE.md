# Start here

## What to do, in order
1. Open report/Capstone_Report.docx. Check your name. Read it fully (1 hour).
2. Run the notebook yourself (30 min): in Google Colab use File > Upload notebook, upload data/credit_card_default.csv with the folder icon, then Runtime > Run all. Grid search takes a few minutes.
3. Read "Ideas in simple words" below, then rewrite the Executive Summary and Conclusion in your own words.
4. Create a PUBLIC GitHub repository named credit-default-capstone (the report uses this link). Choose "uploading an existing file", drag in everything INSIDE this folder, then Commit changes.
5. Open the link in a private window to check it.
6. Submit the .docx, the GitHub link and the text in SUBMISSION_DESCRIPTION.txt.

## Ideas in simple words
- Default: the customer fails to pay.
- EDA: looking at the data before modelling.
- p-value: how surprising the result would be if there were no link. Small means unlikely to be chance alone.
- Effect size: how big the difference is.
- Train / validation / test: study material, mock exam, final exam.
- Cross-validation: five mock exams, then average.
- ROC-AUC: how well risky customers are ranked above safe ones.
- Precision: of those flagged, how many defaulted. Recall: of those who defaulted, how many were flagged.
- Calibration: when the model says 30%, about 30 in 100 default.
- Threshold: the probability at which we act.
- Lift: how many times riskier a group is than average.
- Fairness audit: checking whether errors differ between groups.

## How a 3-4 year data scientist thinks (say these in your viva)
1. Start from the decision: who will act, and what will they do?
2. Always beat a baseline first.
3. Never tune on the test set.
4. Accuracy misleads on imbalanced data.
5. A significant result can still be too small to matter.
6. The threshold is a business choice, not 0.5 by default.
7. Say what the model cannot do.

## Viva questions
1. Why this problem? It has a clear action: help customers before they miss a payment.
2. Why is accuracy not enough? Predicting nobody defaults is already about 78% accurate.
3. Why did accuracy fall from 82% to 62% at the new threshold? We accept more false alarms to find 82.5% of defaulters instead of 34.5%.
4. Is precision of 35% bad? About 2 of 3 flags are false alarms, so the action must be cheap, such as a reminder. Calls go only to the top 10%.
5. Why 0.14? Lowest validation cost when a miss costs 5 and a false alarm 1. Theory for calibrated probabilities gives about 0.17.
6. Why Mann-Whitney and not a t-test? Money values are skewed; it uses ranks.
7. Why Bonferroni? Seven tests raise the chance of a false positive.
8. Why gradient boosting? Highest cross-validated PR-AUC, though random forest is practically equal.
9. Did calibration help much? Only very slightly; the model was already well calibrated.
10. What is data leakage and did you avoid it? Using information unavailable at prediction time. All inputs are from April to September; the target is the following month.
11. Why remove sex and age? To avoid direct use of them. Proxies can remain, so I audited.
12. Biggest fairness finding? Ages 40-49 are underestimated (21.3% predicted, 25.3% actual).
13. Biggest limitation? Old data from one market.
14. What would you do next? Time-based testing, SHAP, newer data, a controlled pilot.
15. Does late payment cause default? The data shows association, not cause.
