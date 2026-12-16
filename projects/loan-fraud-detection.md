# Loan Fraud & Harassment Message Detector

**Repo:** [vvvvvivekkk/loan-fraud-detection](https://github.com/vvvvvivekkk/loan-fraud-detection) · **Last commit:** Nov 2025 · **Tier:** Small ML/NLP project

## Intro
Classifies text messages linked to digital loan apps into Scam/Fraud, Threat/Blackmail, Harassment/Abuse or Legit Financial, with a Low/Medium/High severity, through a Streamlit UI.

## Problem
Illegal loan apps in India harass borrowers with blackmail and fake-payment scams. Keyword spam filters miss these because they rely on social engineering.

## Stack and flow
Python, Sentence-BERT embeddings, Logistic Regression, rule augmentation, Streamlit. Data pipeline scripts: `download_datasets.py` → `merge_datasets.py` / `build_loan_dataset.py` → `clean_dataset.py` → `make_final_dataset.py` (Kaggle data plus synthetic samples) → `model.py` trains → `app.py` serves.

## Strengths
Socially useful problem; a reproducible dataset-building pipeline; semantic embeddings instead of bag-of-words.

## Limitations
Partly synthetic labels, so real-world accuracy is unknown. No reported metrics in the repo. README filename is `README_loan.md`, so GitHub shows no README; rename it.

## Real brief
"Built a Sentence-BERT + logistic-regression classifier that flags scam, blackmail and harassment messages from predatory loan apps with severity levels, including a scripted pipeline to merge Kaggle and synthetic data, served in Streamlit."
