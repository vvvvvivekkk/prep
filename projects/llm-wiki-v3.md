# LLM Wiki V3 — a provenance-first memory substrate for humans and LLM agents

**Repo:** [vvvvvivekkk/LLM-Wiki-v3](https://github.com/vvvvvivekkk/LLM-Wiki-v3) · **Stars:** 20 (most-starred repo) · **Status:** Phases 0–3 built (schema, ingest, eval harness, hybrid retrieval); context compiler and MCP server planned · **Tier:** ⭐ Flagship — strongest systems-design thinking

## Intro
A domain-agnostic knowledge store that compounds over time and serves two readers from one source: humans browsing markdown (Obsidian, CLI, any viewer) and LLM agents retrieving context (via an MCP server, planned for Phase 5). It is the successor to the "LLM wiki" pattern, adding the discipline needed to keep a wiki healthy as it grows.

## Problem / motivation
Agent memory systems tend to rot: facts get silently overwritten, "confidence scores" are made-up floats, vector stores become the only copy of the truth, and LLM writes are invisible. LLM Wiki V3 makes memory auditable and reversible.

## Design principles (the core of the project)
- **Markdown + git is the source of truth.** BM25, vectors and the entity graph are derived and rebuildable (`rebuild`); if it can't be rebuilt from markdown, it doesn't exist.
- **No numeric confidence scores.** Trust comes from a provenance chain (`source_id`, `span`, `extracted_at`, `extractor`), never a stored float.
- **No retention decay.** Old facts are *superseded* (`superseded_by`), not deleted; git records what was true when.
- **Evals gate changes.** No retrieval change ships without an nDCG/MRR delta; no ingest change without a faithfulness delta.
- **Two write paths:** curated (human-reviewed) and autonomous (agent → `pending/` → eval gate → `knowledge/`).
- **Versioned schema, mandatory provenance, no hidden LLM writes** (append-only `audit/log.jsonl`, every write `git revert`-able), small core, **no agent frameworks** (direct LLM API calls with structured output).

## Tech stack
Python package `wiki` (`pyproject.toml`, Makefile, CLI), YAML JSON-schema-style namespace schemas (`schema/v1`: base, entity, concept, source, note), pre-commit validation hook, SQLite graph store, BM25 + dense + graph retrieval with RRF and reranking, pytest (~98 tests with good/bad fixtures per validation rule).

## Architecture and end-to-end flow
```
raw/<sha256>/ (immutable sources) → ingest (chunk → LLM extractor per AGENTS.md → span-check) → pending/
   → validate (schema + provenance + footnotes) → review → knowledge/{entities,concepts,sources,notes}
   → rebuild derived indexes (BM25, dense, graph in SQLite) → query (classify → BM25 + dense + graph walk → RRF → rerank)
   → eval harness (nDCG@10, MRR, recall@k vs baselines) → [planned] context compiler → MCP server
```
- `src/wiki/ingest/`: content hashing, chunking, diffing, pipeline, **span check** that rejects claims drifting from their cited source span.
- `src/wiki/validate.py`, `schema_loader.py`, `frontmatter.py`: every page must match its namespace schema; unknown fields (like `confidence`) are rejected; each substantive claim ends in a `[^src:N]` footnote.
- `src/wiki/retrieve/`: `bm25.py`, `dense.py`, `graph.py` (neighbour walk over typed edges such as `part_of`, `broader`), `fusion.py` (RRF), `rerank.py`, `query.py` (rule-based query typing: lookup / synthesis / temporal).
- `src/wiki/eval/`: harness, metrics, baseline retriever, ingest eval; baselines stored in `evals/baselines/`.
- `AGENTS.md`: a detailed contract for the extractor LLM ("provenance or it doesn't exist", "never invent", "supersede, don't overwrite", structured output only).
- Seed corpus: 19 pages on computing history (Ada Lovelace, Turing, ENIAC, von Neumann architecture…).

## Evaluation
- Retrieval baseline on 12 labelled queries: nDCG@10 **0.978**, MRR **1.0**, recall@5 **1.0** (lookup 1.0, synthesis 0.94, temporal 0.96).
- Phase 3 commit message records the hybrid retrieval gate as **"NOT met, +2.7%"**: the system refused to call its own upgrade a success because it didn't clear the bar. That honesty is a strong interview story.

## Strengths
- Unusually principled design: rebuildability, provenance over confidence, supersession over deletion, eval-gated changes.
- Strong validation discipline with known-good/known-bad fixtures per rule.
- Domain-agnostic schema system; clear phased roadmap with hard gates.

## Limitations
- README still says "Phase 0 (scaffolding)", although ingest, eval and retrieval (Phases 1–3) are in the code. Update it, because visitors (20 stars) read the README first.
- The MCP server and context compiler aren't built yet, so agent integration is still a plan.
- Tiny eval set (12 queries over 19 pages) saturates near 1.0, which makes deltas hard to read. Needs a larger corpus.

## Improved README summary (suggested)
> **LLM Wiki V3** is agent memory you can audit. Facts live in markdown under git with mandatory provenance; indexes are disposable and rebuildable; nothing is overwritten, only superseded; every LLM write lands in `pending/`, is span-checked and validated, and is logged. Retrieval fuses BM25, dense and graph walks with RRF, and every change must beat the eval baseline. **Status:** schema, ingest, eval harness and hybrid retrieval done; MCP server next.

## Real brief
**Resume bullets**
- Designed and built a provenance-first knowledge store for LLM agents: markdown + git as source of truth, versioned schemas with strict validation, span-checked LLM extraction into a review queue, append-only audit log and supersession instead of deletion.
- Implemented hybrid retrieval (BM25 + dense + entity-graph walk, RRF, reranking) with an eval harness that gates every change on nDCG/MRR deltas; ~98 tests; 20 GitHub stars.

**30-second pitch:** "Most agent memory is a vector DB nobody can audit. In LLM Wiki V3 the truth is markdown in git; every fact cites the exact span of its source; LLM writes go to a pending folder and get span-checked; indexes can be thrown away and rebuilt; and no retrieval change ships unless the evals improve. When my own hybrid retrieval only improved 2.7%, below the gate, I recorded it as not met."

**Likely interview questions:** Why no confidence scores? How does the span check work (token overlap vs NLI)? How does supersession affect retrieval ranking? Why avoid agent frameworks? How will the MCP server expose context?
