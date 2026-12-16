# AI Support Triage Agent (repo: orchestrate-agent) 🔒

**Repo:** [vvvvvivekkk/orchestrate-agent](https://github.com/vvvvvivekkk/orchestrate-agent) (private) · **Last commit:** May 2026 · **Tier:** Good agent/RAG project (looks like a take-home challenge)

## Intro
A terminal-based support triage agent: reads tickets from a CSV, classifies each (request type, product area, risk), answers **only** from a provided multi-source help-centre corpus (Claude, HackerRank, Visa docs, ~780 files) with RAG, and escalates to a human whenever it can't answer safely. Writes `output.csv` and a reasoning log.

## Stack and flow
Python, OpenAI embeddings, FAISS (index cached on first run). `code/agent/triage_agent.py` orchestrates → `classifier.py` → `retrieval/retriever.py` → `escalation.py` (deterministic escalation rules) → `response_generator.py` (grounded generation) → `utils/csv_handler.py`, `logger.py`; settings in `config/settings.py`.

## Strengths
Grounded answers with deterministic escalation is the right safety design for support.

## Limitations / notes
- The commit author is "Copilot", so it was largely AI-generated. Say so if you present it.
- The corpus is third-party help-centre content; keep the repo private.
- No evaluation of classification or escalation accuracy in the repo.

**Brief:** "Built a RAG support-triage agent that classifies tickets, answers only from a 780-document help corpus via FAISS, and escalates risky or unanswerable tickets with deterministic rules."
