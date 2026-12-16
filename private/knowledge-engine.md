# spiderAI Knowledge Generation Engine (repo: knowledge-engine) 🔒

**Repo:** [vvvvvivekkk/knowledge-engine](https://github.com/vvvvvivekkk/knowledge-engine) (private) · **Last commit:** Jun 2026 · **Context:** work project. The portfolio describes it as the "Knowledge Generation Engine" at Varavox. It implements the spiderAI™ Knowledge Creation Methodology v3.0 (minto.ai) · **Tier:** ⭐ Flagship work project

## Intro
A filesystem-native engine that turns domain documents (standards, papers, case studies, datasheets) into a verified knowledge graph stored as markdown wiki pages. You drop sources into `raw/`, run slash commands, Claude extracts structured knowledge into `wiki/`, and a human approves it. It then answers natural-language queries against the verified wiki.

## Problem / motivation
Industrial diagnostics knowledge (the first domain is rotating-equipment / motor diagnostics) is scattered across standards, OEM specs and field reports. Agents need a structured, verified domain graph plus workflow graphs to reason safely, and the knowledge needs to be maintainable as sources change.

## Tech stack
Claude Code as the LLM runtime (ADR-0002) moving to native Python ingest (ADR-0012/13); YAML ontologies (`ontology-core.yaml`, `domain-adapter.yaml`); preprocessing extractors with OCR fallback (14 extractors); FastAPI server with SSE streaming (20 endpoints, ADR-0009); a frontend (React components and hooks); LLM response cache; retrieval index (`wiki/index.json`); a test harness (capture/compare baselines, stress test, entity/enrichment/chain-classification verifiers).

## Architecture and flow
1. **Domain setup (once):** record the domain choice in an ADR, add 3–5 seed docs (at least one authoritative reference, one practical report, one multi-topic doc), run `/bootstrap`.
2. **Preprocess:** `preprocess/` extracts text, tables and images; folder names set `source_authority` (standards/papers = high, case studies/datasheets = medium).
3. **Ingest loop:** `/ingest` → proposed wiki pages → `/review` (human approval is a mechanical status change, ADR-0004) → `/lint`.
4. **Immune system (Phases 0–4):** `/immune-verify`, `/immune-structure`, `/immune-surface`, `/immune-discover`, `/immune-resolve` find and resolve contradictions, structural gaps and missing knowledge (quadrant model, ADR-0007).
5. **Query:** `POST /query` streams answers grounded in verified pages, resolves wikilinks to sources and surfaces knowledge gaps; context-aware parameters (supply mode, motor size class…).
6. **Workflow chains:** diagnostic workflow templates in `workflow-chains/`.

## Strengths
- 14 ADRs documenting every major decision (for example "defer Neo4j, the filesystem is the graph").
- Human-in-the-loop verification plus an automated "immune system" for knowledge quality.
- Real harness for regression checks on extraction.

## Limitations
- Single-user: the FastAPI server uses a process-local lock; multi-worker deployment needs an external lock.
- Only one domain bootstrapped, so "domain-agnostic" isn't proven yet; Neo4j sync and workflow generation not built.
- The methodology document is a company's proprietary IP. Keep the repo private and check what you're allowed to show publicly.

## Real brief
"Built the Knowledge Generation Engine: a Claude-driven pipeline that turns technical standards and field reports into a human-verified domain knowledge graph (markdown + YAML ontologies), with a 5-phase 'immune system' for contradictions and gaps, a streaming FastAPI query service over 20 endpoints, and 14 ADRs."
**Interview angle:** why a filesystem graph instead of Neo4j for Phase 0, and how the immune system finds contradictions.
