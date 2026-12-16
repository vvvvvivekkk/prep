# Autonomous GitHub Contributor Bot (repo: scoped_contributor_agent)

**Repo:** [vvvvvivekkk/scoped_contributor_agent](https://github.com/vvvvvivekkk/scoped_contributor_agent) · **Last commit:** Mar 2026 · **Tier:** Good agent project, needs care in framing

## Intro
A Python bot that finds `good first issue` / `help wanted` issues, asks an LLM (GPT-4o or Claude, set in `config.yaml`) for a fix, validates it, and opens a pull request.

## Architecture
`bot/core/issue_fetcher.py` (GitHub Search + filters) → `repo_manager.py` (clone/branch) → `ai_engine.py` + `fixer.py` (generate patch) → `validator.py` (flake8, pytest, generates a basic test if none exist) → `pr_creator.py` (comments on the issue first, then a structured PR with a confidence score). Safety gates: confidence ≥ 0.70, diff ≤ 200 lines, daily PR limit. APScheduler every 6 hours, JSON logs and stats, Docker + compose.

## Strengths
Thoughtful guardrails (confidence, diff size, rate limits, validation before commit).

## Limitations
- Many maintainers treat unsolicited AI PRs as spam, and some projects ban them. Frame this as a research or sandbox project and keep a human approving each PR.
- `__pycache__` committed; no record of PRs it actually got merged.
- Empty sibling repo `scoped_contributor` can be deleted.

## Real brief
"Built an LLM agent that triages beginner GitHub issues, drafts patches, gates them on lint, tests, confidence and diff size, and prepares PRs, with scheduling, structured logging and Docker."
**Interview angle:** how you'd evaluate it (patch acceptance rate on SWE-bench-lite style tasks) and why human review stays in the loop.
