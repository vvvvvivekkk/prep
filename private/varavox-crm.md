# Varavox CRM — white-label lead and call dashboard for voice-agent clients 🔒

**Repo:** [vvvvvivekkk/varavox-crm](https://github.com/vvvvvivekkk/varavox-crm) (private) · **Last commit:** Oct 2026 · **Context:** Varavox (your voice-agent business) · **Tier:** Strong real product

## Intro
The dashboard Varavox's clients log into. It's a white-label layer in front of OmniDimension, the voice-agent platform, showing leads, calls, pipeline and analytics, with PDF/CSV export and automated follow-ups.

## Tech stack
Backend: Node.js + Express + MongoDB Atlas (deploys to Render; spins up a temporary local MongoDB with demo data when `MONGODB_URI` is unset). Frontend: React + Vite + Tailwind on Cloudflare Pages (`app.varavox.in`). Backend tests in `backend/test/`; `render.yaml`.

## Architecture
- Routes: `auth`, `clients`, `contacts`, `deals`, `calls`, `analytics`, `exports`, `intake`, `webhooks`, `admin`
- Services: `omnidimension.js` (voice-platform integration), `webhooks` for call events, `followUpPlanner.js` / `followUps.js`, `outboundPlanner.js` / `outbound.js` (outbound call scheduling), `whatsappCloud.js` (WhatsApp Cloud API), `pdfReport.js`
- Pages: Overview, Leads, Lead detail, Pipeline, Calls, Activity, Analytics, Clients, Admin overview, Billing, Settings
Flow: a call happens on OmniDimension → webhook → lead/contact/call stored per client → follow-up planner schedules WhatsApp or outbound calls → client sees pipeline and analytics → exports a PDF/CSV report.

## Strengths
Real multi-client SaaS for your own business: integrations (voice platform, WhatsApp), automation, admin and billing views, and a zero-setup demo mode.

## Limitations
Depends on OmniDimension's API; production deploy is still on the roadmap (`docs/roadmap.md`).

## Real brief
"Built Varavox CRM, a white-label multi-client dashboard for AI voice agents (Express, MongoDB, React): call webhooks into leads and a pipeline, automated WhatsApp and outbound follow-ups, analytics and PDF/CSV reports."
