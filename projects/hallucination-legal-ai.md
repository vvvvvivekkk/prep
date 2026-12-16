# Reducing Hallucinations in Legal AI using RAG (repo: -hallucination-legal-ai) — earlier production-style version

**Repo:** [vvvvvivekkk/-hallucination-legal-ai](https://github.com/vvvvvivekkk/-hallucination-legal-ai) · **Last commit:** Aug 2026 · **Successor:** [LEGAL-AI-PROG](legal-ai-prog.md) · **Tier:** Strong (engineering-heavy)

## Intro
A citation-verified legal question-answering system built as a college mini project, IEEE-paper draft and startup blueprint. Compared with LEGAL-AI-PROG it is heavier on production infrastructure: Qdrant, PostgreSQL, Redis, Alembic migrations, auth, rate limiting, metrics, a Next.js 15 frontend, Docker and CI.

## Tech stack
FastAPI, Pydantic v2, Qdrant, sentence-transformers, rank-bm25 (hybrid BM25 + dense), PyMuPDF + Tesseract OCR, LangChain text splitters, SQLAlchemy async + asyncpg (PostgreSQL), Redis, Alembic, PyJWT + bcrypt, Prometheus client, tenacity, Poetry; Next.js 15 frontend with stores and tests; Docker; GitHub Actions CI (backend: lint + pytest; frontend: typecheck + tests + build).

## Architecture
- `app/ingestion/`: loader, parser (with OCR), cleaner, metadata, dedup, chunker (summary-augmented), embedder, pipeline
- `app/retrieval/`: hybrid BM25 + dense over Qdrant
- `app/generation/`: prompts, LLM client, ranking, citations, `verification.py`, `hallucination.py`, `confidence.py`, formatter, conversation memory
- `app/api/routes/`: auth, chat, conversations, generation, ingest, search, share, admin, health
- `app/core/`: logging, metrics, middleware, rate limiting, security
- `frontend/`: Next.js chat UI, a `verify` page, UI components
- `tests/`: 15 backend test modules plus frontend component/store tests

## Strengths
Production plumbing that most student RAG projects lack: migrations, auth, rate limits, metrics, CI, Docker Compose.

## Limitations
Single hallucination/confidence stage rather than the layered V1–V6 chain of the successor. Poetry `authors` says "Legal AI RAG Contributors"; README claims "IEEE paper ready" before evaluation was done. The repo name starts with a hyphen, which is awkward to link and clone; rename it (for example `legal-rag-platform`).

## How to present both legal repos
Treat them as one project with two stages: **v1** (this repo) proved the production stack; **v2** (LEGAL-AI-PROG) added the research contribution (V1–V6 chain, ablations, paper). In interviews: "I first built the platform, then realised one hallucination check wasn't enough, so I redesigned verification as a layered chain and measured each layer."

## Real brief
"Built a production-style legal RAG platform (FastAPI, Qdrant, PostgreSQL, Redis, Next.js 15) with OCR ingestion, hybrid BM25 + dense retrieval, citation verification, hallucination flags and confidence scores, JWT auth, rate limiting, Prometheus metrics, Docker and CI."
