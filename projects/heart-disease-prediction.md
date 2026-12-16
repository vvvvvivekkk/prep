# Heart Disease Prediction — PyTorch MLP with baselines

**Repo:** [vvvvvivekkk/heart-disease-prediction](https://github.com/vvvvvivekkk/heart-disease-prediction) · **Last commit:** Oct 2026 · **Tier:** Well-engineered course project

## Intro
A compact PyTorch MLP that predicts heart disease from 13 clinical features (UCI Cleveland dataset), built for a deep-learning PBL assignment.

## Stack and flow
PyTorch, scikit-learn, pytest, notebook EDA, small web app (`app.py`). `src/data.py` (stratified deterministic split, scaling + one-hot) → `src/model.py` / `train` with early stopping → `src/evaluate.py` → `src/cross_validate.py` (5-fold) → `src/baselines.py` (LR, RF, GB). Results saved in `results/`. Slides and a presentation guide in `docs/`.

## Results (from `results/`, test set n = 46)
| Model | Accuracy | F1 | ROC-AUC |
|---|---|---|---|
| MLP | 0.76 | 0.78 | 0.88 |
| Logistic Regression | 0.83 | 0.85 | 0.87 |
| Gradient Boosting | 0.76 | 0.79 | 0.86 |
| Random Forest | 0.72 | 0.76 | 0.85 |

## Strengths
Honest engineering: baselines, cross-validation, saved configs and tests. The results openly show logistic regression matching the neural net, which is the correct takeaway for small tabular data.

## Limitations
303-row dataset and a 46-sample test set, so metrics have wide variance.

## Real brief
"Built a reproducible PyTorch MLP for heart-disease prediction with early stopping, 5-fold CV, classical baselines and a pytest suite. Showed a tuned logistic regression matches the MLP (AUC 0.87 vs 0.88) on small tabular data."
