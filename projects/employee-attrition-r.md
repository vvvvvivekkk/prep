# Employee attrition projects in R (employAttrition, Employee-Attrition-Prediction-and-Analysis) and eomployeburnout

## employAttrition — AI-based attrition detection system
**Repo:** [vvvvvivekkk/employAttrition](https://github.com/vvvvvivekkk/employAttrition) · Mar 2026
End-to-end R system: `data_cleaning.R` → `eda_analysis.R` → `model_training.R` (caret, randomForest, rpart, e1071) → `prediction.R`, a Shiny dashboard (`shinydashboard`, plotly, CSV upload via shinyFiles) that predicts stay/leave plus burnout level and risk category, and an R Markdown report.

## Employee-Attrition-Prediction-and-Analysis
**Repo:** [vvvvvivekkk/Employee-Attrition-Prediction-and-Analysis](https://github.com/vvvvvivekkk/Employee-Attrition-Prediction-and-Analysis) · Apr 2026
IBM HR Analytics dataset; numbered scripts 01–07 (load, preprocess, EDA, feature selection, LR/DT/RF models, evaluation, insights) plus a Shiny app. Commits a stray `Rplots.pdf` and `dir_from_input.txt`.

## eomployeburnout
**Repo:** [vvvvvivekkk/eomployeburnout](https://github.com/vvvvvivekkk/eomployeburnout) — the burnout-prediction sibling (see its own section in [small-projects.md](small-projects.md)).

**Strengths:** shows R, Shiny and a clean scripted analysis pipeline.
**Limitations:** the IBM attrition dataset is a very common course dataset; the two repos overlap heavily. Merge them into one and keep the stronger Shiny app.
**Brief:** "Built an R/Shiny HR analytics app that cleans employee data, compares LR, decision-tree and random-forest attrition models and scores burnout risk."
