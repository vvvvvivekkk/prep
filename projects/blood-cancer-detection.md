# Blood Cancer Identification — hybrid ensemble of CNNs for ALL classification

**Repo:** [vvvvvivekkk/blood-cancer-detection](https://github.com/vvvvvivekkk/blood-cancer-detection) · **Last commit:** Oct 2026 · **Tier:** Strong medical-imaging project (client-style deliverable)

## Intro
Classifies peripheral blood smear images into four Acute Lymphoblastic Leukemia (ALL) classes with three transfer-learning CNNs (MobileNetV2, EfficientNetB0, DenseNet121) combined by a hybrid ensemble (weighted soft voting and a stacked logistic-regression meta-classifier, choosing whichever has better macro-F1). Runs from a web dashboard with Grad-CAM explanations. Research/educational only.

## Problem / motivation
Manual smear review is slow and expert-dependent; a reliable, explainable classifier can support screening in resource-limited labs.

## Tech stack
TensorFlow/Keras, scikit-learn (meta-classifier), Grad-CAM, FastAPI backend with background jobs (`api/main.py`, `api/jobs.py`), vanilla JS dashboard with charts, Colab training notebook, SHA-256-verified bundled models (`dist/models.zip.part*`, ~105 MB), out-of-distribution stats and uncertainty thresholds, Kaggle API integration.

## Architecture and flow
```
PBS image 224×224 → MobileNetV2 / EfficientNetB0 / DenseNet121 → 3 × softmax(4)
   → weighted soft voting  ┐
   → stacked meta-classifier ┴→ pick better macro-F1 → class + confidence (+ Grad-CAM)
```
Three setup tiers: (1) 5-minute demo with 40 held-out demo images and bundled models; (2) download the full Kaggle test set (487 images); (3) retrain on Colab GPU (~40 min) or CPU (~1.5 h). The README results table is regenerated from `results/metrics.json`.

## Results (487 held-out test images)
| Model | Accuracy | Macro-F1 | ROC-AUC |
|---|---|---|---|
| MobileNetV2 | 96.92% | 0.966 | 0.998 |
| EfficientNetB0 | 91.38% | 0.911 | 0.997 |
| DenseNet121 | 98.97% | 0.989 | 0.999 |
| Ensemble (voting) | 98.36% | 0.981 | 0.9995 |
| **Ensemble (stacking, selected)** | **98.97%** | **0.988** | **0.9997** |

## Strengths
- Reproducible and honest: held-out demo images, checksummed models, results regenerated from a metrics file, and the README admits the ensemble only **ties** the best single backbone.
- Product polish: dashboard, Grad-CAM, OOD and uncertainty thresholds, docs (report, IEEE-style paper, presentation, narrated video script).

## Limitations
- One public dataset of pre-cropped single cells; no segmentation, no external validation, so near-99% accuracy will not transfer directly to real slides.
- Default `admin / admin` login; change it before any deployment.
- Large binary deliverables (docx/pptx/pdf, model parts) committed to git.

## Real brief
**Resume bullet:** "Built a hybrid ensemble (MobileNetV2, EfficientNetB0, DenseNet121 with soft voting and a stacked meta-classifier) for 4-class ALL blood-smear classification reaching 98.97% accuracy / 0.9997 ROC-AUC on 487 held-out images, served through a FastAPI dashboard with Grad-CAM, OOD detection and uncertainty thresholds."
**Interview angle:** why the ensemble didn't beat DenseNet121, and what external validation you'd need before trusting 99%.
