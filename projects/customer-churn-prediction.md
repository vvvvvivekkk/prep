# Customer Churn Prediction

**Repo:** [vvvvvivekkk/Customer-Churn-Prediction](https://github.com/vvvvvivekkk/Customer-Churn-Prediction) · **Last commit:** Mar 2026 · **Tier:** Classic ML exercise

## Intro
Predicts which telecom customers will leave, using the 7,043-row Telco churn dataset.

## Stack and flow
pandas, scikit-learn, XGBoost, Matplotlib/Seaborn. `notebook/eda.py` cleans and explores → `notebook/train.py` trains an `XGBClassifier`, prints accuracy, ROC-AUC and confusion matrix, and plots top-15 feature importances → `app/app.py` + `index.html` serve predictions.

## Strengths
End-to-end (EDA → model → small web app) and reports AUC, not only accuracy.

## Limitations
README lists models (logistic regression, decision tree) that `train.py` doesn't train; only XGBoost is in code. No `requirements.txt` although the README says to install it; no class-imbalance handling; well-known Kaggle dataset.

## Real brief
"Trained an XGBoost churn model on the Telco dataset with EDA, ROC-AUC evaluation and feature-importance analysis, served through a small web app." Fine as a fundamentals project; don't lead with it.
