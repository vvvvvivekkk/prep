# AI Medical Report Simplification (repo: medicalai) 🔒

**Repo:** [vvvvvivekkk/medicalai](https://github.com/vvvvvivekkk/medicalai) (private) · **Last commit:** Mar 2026

FastAPI app that helps patients understand lab reports: OCR (Tesseract + OpenCV) → `report_parser.py` extracts parameters → `abnormality_engine.py` checks reference ranges → `ai_explainer.py` explains in plain language with Gemini and a rule-based fallback → `trend_analysis.py` across reports → `report_generator.py`; SQLAlchemy models, auth, report cache, Jinja templates.

**Note:** this is the same idea as the report module in [HealthSync](../projects/healthsync.md). Choose one healthcare project to present.
**Brief:** "Built an OCR + Gemini pipeline that extracts lab values, flags abnormal results against reference ranges, explains them in plain language and tracks trends."
