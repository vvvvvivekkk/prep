# prep — project briefs

One file per GitHub project under [`projects/`](projects/), written from the actual repo contents (code, README, tests, results) as of December 2026. Each brief covers: intro, problem/motivation, tech stack, end-to-end architecture/flow, features, strengths, limitations, a suggested improved README summary, and a short resume/interview-ready brief. Big projects get the full treatment; small ones get a short note.

Numbers quoted (accuracy, test counts, benchmark results) come from the repos themselves. Where a repo has no results yet, the brief says so rather than guessing.

**Coverage:** all 84 public repos in [`projects/`](projects/), and all 21 private repos in [`private/`](private/README.md) (client work, Varavox, IgniteXT).

---

## 📬 Applications & interview prep

- **[Interview_Prep_Vivek_Reddy.pdf](Interview_Prep_Vivek_Reddy.pdf)** — project status check, your intro (30s/60s/2min), project pitches with numbers, 20 HR questions with answers, technical Q&A, questions to ask, interview-day checklist.
- **[applications.md](applications.md)** — every internship / TEEP lab application: status, date, contact, which resume was sent, and what to revise if they reply.
- **[resumes/](resumes/)** — the tailored resume versions sent: `VisionRobotics` (drones, robotics, CV), `VisionManufacturing` (defect inspection, smart manufacturing), `AI_LLM` (LLMs, RAG, agents).

When a reply arrives: update the row's status in `applications.md`, check which resume that lab saw, then read the matching "Prep notes" row and the project brief under `projects/`.

---

## ⭐ Tier 1: lead with these (deep write-ups)

| Project | One line | Stack highlights |
|---|---|---|
| [Legal AI (LEGAL-AI-PROG)](projects/legal-ai-prog.md) | Legal RAG that only answers when it can prove it: V1–V6 verification chain, ablations, paper | SAC chunking, LanceDB hybrid + RRF, reranker, NLI, FastAPI, React |
| [Hoppo](projects/hoppo.md) | Multi-tenant campus delivery platform with race-free dispatch | NestJS, Prisma, PostGIS, Redis, Next.js, Expo, monorepo |
| [Trajectory Eval CI Gate](projects/trajectory-eval-ci-gate.md) | Grades every step of an agent run and blocks regressing PRs; 182 tests | Python, 8 graders, hard safety rules, cost and flakiness tracking, GitHub Actions |
| [hybrid-retrieval-lab](projects/hybrid-retrieval-lab.md) | Measured BM25 + dense + RRF + reranking on BEIR with leakage-free tuning; 6 findings | Python, cross-encoders, HNSW, metrics from scratch |
| [LLM Wiki V3](projects/llm-wiki-v3.md) | Provenance-first, git-backed memory for agents with eval-gated changes (20 ⭐) | Python, schemas, span-check, BM25 + dense + graph retrieval |
| [DRONE-MAP (SkyMap)](projects/drone-map.md) | Delivery-drone map, 9-class detector and mission loop trained synthetic-to-real | YOLO11, procedural cities, A* planner, ONNX/TensorRT, MAVLink SDK |
| [EduPulse](projects/edupulse.md) | Adaptive student interventions: Random Forest + linear Thompson sampling, versioned policy | FastAPI, PostgreSQL, scikit-learn, React, 66 + 20 tests, Playwright |

## Tier 2: strong supporting projects

| Project | One line |
|---|---|
| [-hallucination-legal-ai](projects/hallucination-legal-ai.md) | Earlier production-style legal RAG (Qdrant, Postgres, Redis, Next.js 15, CI) |
| [Blood cancer detection](projects/blood-cancer-detection.md) | CNN ensemble for 4-class ALL, 98.97% acc on 487 held-out images, Grad-CAM dashboard |
| [Chemora Extract](projects/chemora-pipeline.md) | PDF → chemical structures/reactions with review canvas; 50% → 84.6% exact via per-commit benchmark |
| [selfloom](projects/selfloom.md) | 1.8 MB Rust MCP memory server, markdown + git + FTS5 |
| [Agent Arena](projects/agent-arena.md) | Live two-agent debate with an LLM judge over SSE, with tests |
| [Python Fun World](projects/python-fun-world.md) | Hand-written Python interpreter in TypeScript powering a kids' coding PWA |
| [AI Memory Lantern](projects/ai-memory-lantern.md) | Team project: photo + grandparent's voice → memory film (Whisper, local LLM, FFmpeg) |
| [UAV Tello face recognition](projects/uav-tello-face-recognition.md) | Tello flight console with live YOLO26 recognition and verified auto-capture |
| [Weed detection for crops](projects/weed-detection-for-crops.md) | YOLO11 domain-shift benchmark for drone weed detection on edge hardware |
| [HealthSync](projects/healthsync.md) | 8-module FastAPI health platform with report extraction and risk scoring |
| [Claude Video Editor](projects/claude-video-editor.md) | Claude Code multi-agent pipeline for short-form video editing |
| [GitHub contributor bot](projects/github-contributor-bot.md) | LLM issue-fixing agent with lint/test/confidence gates |
| [Claude Burn](projects/claude-burn.md) | MV3 Chrome extension that reads claude.ai's stream for live tokens/sec |
| [Heart disease prediction](projects/heart-disease-prediction.md) | PyTorch MLP with baselines and CV; honest result that LR matches it |
| [Trainy (traine)](projects/trainy-traine.md) | Spring Boot + React training platform with polls and AI chat |
| [aist](projects/aist.md) | TS/Playwright AI-security recon CLI (built by an autonomous agent; see note) |

## Tier 3: solid smaller projects

[SmartNotes](projects/smart-notes.md) · [PDF ChatBot](projects/pdf-chatbot.md) · [Tokenizer-GPT](projects/tokenizer-gpt.md) · [Air quality TFT](projects/air-quality-prediction.md) · [CPS DoS simulation](projects/cps-two-hop-dos-simulation.md) · [Class Squad](projects/class-squad-crm-cs.md) · [Loan fraud detector](projects/loan-fraud-detection.md) · [Crime rate prediction](projects/crime-rate-prediction.md) · [Healthcare app family](projects/healthcare-apps-family.md) · [agri-sync](projects/agri-sync.md) · [PF Sahay](projects/pf-sahay.md) · [Travel agent AI](projects/travel-agent-ai.md) · [Eye-controlled mouse](projects/eye-controlled-mouse.md) · [Expense splitter](projects/expense-track-split.md) · [Secure image transfer](projects/secure-image-transfer.md) · [Medical image enhance](projects/medical-image-enhance-compress.md) · [Employee attrition (R)](projects/employee-attrition-r.md) · [Trainee management](projects/trainee-management.md) · [Customer churn](projects/customer-churn-prediction.md) · [Voice agent](projects/voice-agent.md) · [Cheat Offline](projects/cheat-offline.md)

## Websites and client work

[Golden Spoon](projects/golden-spoon.md) · [Kedar's oil](projects/kedars-oil.md) · [Mugdha Realty concept](projects/web-mugdha-realty.md) · [Portfolio sites + profile](projects/portfolio-sites.md) · [English Spin](projects/learn-eng.md) · [Mando (Mandarin)](projects/mandarin-app.md) · [CGPA calculator](projects/cgpa-calculator.md) · [generate-certificate](projects/generate-certificate.md)

## Teaching, notes and guides

[AI Engineer curriculum](projects/ai-engineer-curriculum.md) · [AI filmmaking guide](projects/ai-filmmaking-guide.md) · [Enterprise AI handbook](projects/enterprise-ai-engineering.md) · [TAIWAN-MS](projects/taiwan-ms.md) · [RAD-SCHOOLS archive](projects/rad-schools.md) · [DSA practice](projects/dsa-practice.md) · [Instagram analytics](projects/instagram-user-analytics.md) · [F.R.I.D.A.Y](projects/friday-voice-assistant.md)

## Small, empty and duplicate repos

[small-projects.md](projects/small-projects.md) covers learning repos, empty placeholders and duplicates.

---

## ⚠️ Things to fix on GitHub

1. **[LEGAL-AI](projects/legal-ai-copied.md) is a copy of Fan Luo's Apache-2.0 Legal-RAG.** Keep it off the resume. Either make it private, or turn it into an honest fork with credit to the original author.
2. **Committed secrets:** `health` and `campushealth` contain a `.env` with `MONGO_URI` and `JWT_SECRET`. Rotate them and remove the file. (`CRM-CS/.env` only holds a public script URL, but keep `.env` out of git.)
3. **[aist](projects/aist.md)** was committed entirely by an autonomous agent account. Describe it that way.
4. **[instagram-user-analytics](projects/instagram-user-analytics.md)** contains an unrelated "Sales vs Target" Power BI project. Remove it.
5. **Stale READMEs on top projects:** LLM Wiki V3 says "Phase 0" though Phases 1–3 are built; Tokenizer-GPT still has the create-next-app README; LEGAL-AI-PROG licence is "TBD".
6. **Clean-up:** delete or make private the 6 empty repos and 3 duplicates listed in [small-projects.md](projects/small-projects.md); remove committed `__pycache__`, `lightning_logs`, `chroma_db` folders; fix misspelt names (`edupluse`, `weed-dejection-for-crop`, `ai-memeory-lanter`, `eomployeburnout`, `protfolio`).
7. **Pin the Tier 1 projects** on the GitHub profile.
