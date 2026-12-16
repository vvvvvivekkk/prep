# Health Center Management System (repos: health, campushealth)

**Repos:** [health](https://github.com/vvvvvivekkk/health), [campushealth](https://github.com/vvvvvivekkk/campushealth) · **Last commit:** Oct 2025 · the two repos are identical.

MEAN-style stack (Express + MongoDB backend, Angular/TypeScript frontend) for a campus health centre: JWT auth with Admin, Doctor and Student roles; doctors manage medical records and approve or reject appointments; students book appointments and view their records; search by name, ID or disease.

**⚠️ Security issue:** both repos commit a `.env` with `MONGO_URI` and `JWT_SECRET`. Rotate those values, delete the file from the repos (and history), and add `.env` to `.gitignore`.
**Advice:** delete one of the duplicates. Several overlapping docs (UPDATE_SUMMARY, WORKFLOW_GUIDE, TROUBLESHOOTING).
**Brief:** "Built a role-based campus health-centre system (Express, MongoDB, Angular) for appointments and medical records." Early project; HealthSync supersedes it.
