# HealthSync — AI-assisted healthcare platform

**Repo:** [vvvvvivekkk/-HealthSync](https://github.com/vvvvvivekkk/-HealthSync) · **Last commit:** Apr 2026 · **Earlier copy:** [careconnectt](https://github.com/vvvvvivekkk/careconnectt) (same backend, fewer modules) · **Tier:** Solid full-stack project

## Intro
HealthSync is a full-stack healthcare web app with a FastAPI backend and a plain HTML/CSS/JS frontend. It puts several patient-facing tools in one place: medical-report analysis, health-risk scoring, a health chatbot, skin-image classification, menstrual-cycle tracking, appointments, and video consultations through embedded Jitsi.

## Problem / motivation
Patients juggle separate apps for reports, appointments, reminders, and consultations, and lab reports are hard for non-doctors to read. HealthSync tries to give one dashboard that reads a report, explains what is out of range, tracks trends across reports, and connects the patient to a doctor.

## Tech stack
| Layer | Technology |
|---|---|
| Backend | FastAPI, SQLAlchemy, SQLite |
| Auth | JWT + bcrypt, role-based (patient / doctor) |
| ML / AI | TensorFlow/Keras skin classifier (`.h5`, auto-downloaded), OpenAI API for report extraction and chatbot, rule-based risk scoring |
| External data | WAQI air-quality API for environment-aware tips |
| Video | Jitsi Meet (embedded) |
| Frontend | HTML, CSS, vanilla JS (`frontend/pages/*.html`, `js/api.js`) |

## Architecture and end-to-end flow
```
Browser (static pages) ──fetch──► FastAPI (main.py)
                                   ├─ routers/: auth, reports, appointments, chatbot,
                                   │            cycle_tracking, health_tips, image_detection, telemedicine
                                   ├─ services/: ml_predictor, chatbot_engine, image_model,
                                   │             cycle_predictor, environment, notification
                                   └─ SQLite via SQLAlchemy models (user, appointment, report, ...)
```
1. User registers/logs in and gets a JWT.
2. **Report upload:** `ml_predictor.extract_text_from_file` pulls text (falls back to LLM vision for images), `extract_metrics_from_text` + `_normalize_extracted_metrics` map values like glucose or haemoglobin, then `analyze_report` compares them with reference ranges.
3. **Risk scoring:** `predict_health_risks` builds per-metric time series across a user's reports and scores cardiovascular, diabetes, kidney and anaemia risk from distance-from-normal and trend.
4. **Progress:** `compare_report_progress` shows how the top metrics moved between reports.
5. **Skin check:** an uploaded photo goes to the Keras classifier in `image_model.py` / `image_detector.py`.
6. **Cycle tracking:** `cycle_predictor.py` predicts the next period and flags irregular cycles.
7. **Tips:** `environment.py` pulls air-quality data and combines it with the user's conditions.
8. **Appointments and telemedicine:** schedule/reschedule with reminders (`notification.py`), then join a Jitsi room.

## Features
- 8 modules in one app, Swagger docs at `/docs`
- Report OCR/extraction with an LLM fallback and JSON-safe parsing
- Multi-report trend analysis and condition risk scores
- Skin-condition image classifier
- Cycle prediction and irregularity analysis
- Doctor/patient roles, demo accounts, encrypted storage key in config

## Strengths
- Real breadth: auth, ORM models, file upload, ML inference, third-party APIs and video in one codebase.
- Clean router/service split in the backend.
- Risk scoring is transparent (hand-written scoring functions), so it is explainable in an interview.

## Limitations
- SQLite and a static frontend; not built for concurrent multi-user production.
- Risk scores are heuristic, not clinically validated. The skin model is a downloaded pretrained classifier, not trained here.
- No automated tests. Several one-off migration scripts (`final_fix.py`, `force_migrate.py`) show schema changes were patched by hand.
- Windows-only setup instructions and hard-coded local paths in the README.
- `careconnectt` is a duplicate earlier version committed with a `Desktop/Viv/Proj/` path. Archive it or delete it.

## Improved README (suggested)
> **HealthSync** — a FastAPI + vanilla-JS health dashboard. Upload a lab report and get extracted metrics, out-of-range flags, trends across reports and risk scores for four conditions. Also includes a health chatbot, a skin-image classifier, cycle tracking, appointments and Jitsi video consults.
>
> **Run:** `cd backend && pip install -r requirements.txt tensorflow && cp .env.example .env && python main.py` then open `http://127.0.0.1:8000`. API docs at `/docs`.
>
> **Disclaimer:** educational project, not a medical device.

## Real brief
**Resume bullets**
- Built a FastAPI healthcare platform with 8 modules (reports, risk scoring, chatbot, skin-image classification, cycle tracking, appointments, telemedicine) and JWT role-based auth.
- Wrote a lab-report pipeline that extracts metrics from PDFs/images (LLM-vision fallback), normalises them, and scores cardiovascular, diabetes, kidney and anaemia risk from multi-report trends.

**30-second pitch:** "HealthSync is a one-stop patient dashboard. You upload a lab report, it extracts the numbers, flags what's out of range, and tracks how you're trending across reports. Around that I built appointments, video consults with Jitsi, a skin-image classifier and cycle tracking, all on FastAPI with JWT auth."

**Likely interview questions:** How do you extract metrics reliably from messy reports? Why heuristic risk scores instead of a trained model? How would you move this off SQLite and secure health data (HIPAA-style)?
