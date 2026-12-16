# Healthcare app family: CareConnect, MedSync AI (Intelligent-Healthcare), health, campushealth

vivek built several healthcare web apps in early 2026. The most complete one is [HealthSync](healthsync.md). The others:

## CareConnect
**Repo:** [vvvvvivekkk/CareConnect](https://github.com/vvvvvivekkk/CareConnect) · Apr 2026
FastAPI + SQLite + Jinja2 templates. Patient and doctor registration with JWT, doctor directory, appointment booking with auto-generated Jitsi links, doctor dashboard with treatment notes, report upload/download, period tracker with next-cycle prediction, rule-based health tips, and a chatbot with OpenAI and an offline fallback.

## MedSync AI (repo: Intelligent-Healthcare)
**Repo:** [vvvvvivekkk/Intelligent-Healthcare](https://github.com/vvvvvivekkk/Intelligent-Healthcare) · Apr 2026
Flask with blueprints, SQLite, session auth with roles. Symptom-analysis chatbot on OpenRouter (Llama 3.3 70B) with a local fallback that recommends a doctor specialty; doctor search; recurring weekly availability turned into monthly slots; OTP email verification at signup; a consultation OTP the patient shares to close the visit; emergency cancel and reschedule; notifications. The OTP flows are the most distinctive feature here.

## health and campushealth
See [health-campushealth.md](health-campushealth.md).

**Overall advice:** these overlap heavily. Pick HealthSync (or MedSync for the OTP/slot logic) as the one healthcare project, and archive the rest so the profile doesn't look repetitive.
