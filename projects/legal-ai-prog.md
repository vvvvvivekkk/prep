# Legal AI — hallucination-resistant legal RAG with a V1–V6 verification chain (repo: LEGAL-AI-PROG)

**Repo:** [vvvvvivekkk/LEGAL-AI-PROG](https://github.com/vvvvvivekkk/LEGAL-AI-PROG) · **Last commit:** Dec 2026 · **Earlier version:** [-hallucination-legal-ai](hallucination-legal-ai.md) · **Tier:** ⭐ Flagship — research project with a paper

## Intro
A retrieval-augmented legal Q&A system where every answer is checked against its sources before it is shown, and each answer ships with a structured, auditable proof of where every claim came from. It comes with a React product UI, a FastAPI backend, two interchangeable backends (plain Python reference and a LangChain port), ablation experiments, a research paper, an explainer video and a system guide.

## Problem / motivation
LLMs hallucinate on legal questions: invented facts, misattributed case law and citations to provisions that don't say what's claimed. Plain RAG doesn't fix it, because fixed-size chunking destroys legal structure, retrieval doesn't check that a source *supports* a claim, and most systems have a single hallucination check, if any. In law, one wrong citation is unacceptable.

## Tech stack
| Layer | Choice |
|---|---|
| Language | Python 3.11+ |
| Chunking | custom Summary-Augmented Chunking (SAC) |
| Embeddings | BGE-M3 / GTE-Large (pluggable; small local model in dev) |
| Vector DB | LanceDB (embedded, file-based) with native hybrid search |
| Lexical | LanceDB full-text index (BM25), fused with reciprocal rank fusion |
| Reranker | BGE cross-encoder |
| Generation | Claude Haiku by default; GPT-4o, Gemini and Groq adapters via `LLM_PROVIDER` |
| Verification NLI | roberta-large-mnli or a legal NLI model |
| Backend | FastAPI (`src/api`) or LangChain port (`lc/api.py`), same port and contract |
| UI | React + Vite + React Router: Home, Ingest, Ask, Search, Evaluation |
| Deploy | GitHub Codespaces one-click, Dockerfile for Hugging Face Spaces |

## Architecture and end-to-end flow
```
Ingestion → SAC chunking → Embedding → LanceDB (vector + FTS + RRF) → Rerank
   → Citation-forced generation → Verification chain V1–V6 → VCS gate (answer | abstain)
   → FastAPI ⇄ React SPA
```
1. **Ingest** (`src/ingestion`): load PDFs/text, clean, extract metadata.
2. **SAC chunking** (`src/chunking`): chunks keep their place in the hierarchy (act → chapter → section → clause) and are embedded together with a summary of their parent section.
3. **Index** (`src/embedding`, `src/indexing`): dense vectors plus a full-text index in LanceDB on disk; no server process.
4. **Retrieve** (`src/retrieval`): hybrid search with RRF, then cross-encoder reranking.
5. **Generate** (`src/generation`, `adapters/`): the LLM must attribute every claim to a chunk id; unattributed claims count as violations.
6. **Verify** (`src/verification`):
   - **V1** citation existence (`v1_citation.py`)
   - **V2** NLI entailment of claim by cited chunk (`v2_entailment.py`, `nli.py`)
   - **V3** atomic claim fidelity scoring (`v3_atomic.py`)
   - **V4** self-consistency cross-check (`v4_consistency.py`)
   - **V5** a single calibrated Verification Confidence Score with abstention (`v5_vcs.py`)
   - **V6** a structured Proof Object per answer: claim → source chunk → verbatim quote → verdict (`v6_proof.py`)
7. **Serve**: API routes for ingest, query, retrieve, documents, chats, stats, evaluation and an embedding map; the Ask page folds the per-claim proof into each answer.

## Evaluation (all logged under `experiments/`)
- **Chunking/retrieval ablation:** 5 synthetic statutes, 10 labelled questions; SAC F1 **0.417** vs **0.333** for paragraph chunking.
- **Verification ablation:** 28 deliberately corrupted claims; the full chain surfaced **none** as verified; removing only the V5 gate let **all 28** through.
- **LangChain vs plain Python:** identical retrieval rankings and verification decisions.
- **End-to-end human test through the UI:** 5 real documents (ContractNLI, CUAD contracts, a statute), 15 questions with answers written beforehand: **no wrong answer shown as verified**; 4/15 false abstentions, 2 caused by parser bugs since fixed.
- Not done yet: LegalBench-RAG, real Indian statutes, threshold calibration on held-out data.

## Features
Per-claim citations and proof objects · abstention instead of guessing · hybrid local retrieval with no DB server · swappable LLM providers · ingest single files, many files or a folder (27-file crime demo pack) · evaluation page in the UI · paper, system guide PDF, 2-minute explainer video and teaser · Codespaces hosting.

## Strengths
- **Defence in depth:** six verification layers instead of one check, with an ablation that shows which layer matters (V5 gate).
- **Honest evaluation:** small but real experiments, failure cases reported (false abstentions), and a clear list of what hasn't been run.
- Research framing: related-work table (SAC from Reuter et al. NLLP 2025, RAGTruth, LegalBench-RAG, Magesh et al.) mapped to concrete improvements.
- Engineering maturity: phase docs with definitions of done, two backend implementations cross-checked for equivalence, production architecture doc.

## Limitations
- Evaluation sets are tiny (10 and 15 questions, synthetic statutes), so the numbers are indicative, not statistically strong.
- No automated test suite in this repo (the earlier `-hallucination-legal-ai` had CI and tests).
- NLI and self-consistency add latency and cost per answer; no latency numbers reported.
- Licence is "TBD"; set one (MIT or Apache-2.0) before sharing widely.
- Windows-first start scripts.

## Improved README summary (suggested top of README)
> **Legal AI** answers legal questions only when it can prove the answer. Each claim must cite a retrieved chunk and pass six checks (citation exists, NLI entailment, atomic fidelity, self-consistency, a calibrated confidence gate, and a proof object with the verbatim quote). If the evidence isn't there, it abstains.
> In tests, the full chain let **0 of 28** corrupted claims through, and **no wrong answer was shown as verified** across 15 end-to-end questions on real contracts.
> Stack: SAC chunking · LanceDB hybrid (vector + BM25 + RRF) · BGE reranker · Claude/GPT/Gemini/Groq · FastAPI · React. Paper: `docs/paper/paper.pdf`.

## Real brief
**Resume bullets**
- Built a hallucination-resistant legal RAG system with summary-augmented hierarchical chunking, LanceDB hybrid retrieval (dense + BM25 + RRF), cross-encoder reranking and citation-forced generation behind FastAPI and a React UI.
- Designed a six-layer verification chain (citation check, NLI entailment, atomic-claim fidelity, self-consistency, calibrated confidence gate with abstention, per-claim proof objects); in ablations it blocked all 28 injected false claims, and end-to-end tests on real contracts showed no wrong answer marked verified.
- Wrote up the method and ablations as a research paper; improved retrieval F1 from 0.33 to 0.42 with summary-augmented chunking.

**30-second pitch:** "Legal AI is a RAG system that refuses to answer unless it can prove it. Every sentence has to cite a chunk, and then six checks run, from 'does this citation exist' to NLI entailment to a calibrated confidence score. If it isn't confident, it abstains. I ran ablations: with the full chain, none of 28 planted false claims got through; take away the confidence gate and all of them do."

**Likely interview questions**
- How is the VCS calibrated, and how would you choose the abstention threshold on held-out data?
- Why LanceDB over Qdrant/FAISS? How does RRF work?
- What does V4 self-consistency add on top of NLI entailment?
- Cost and latency of the chain; which layers would you drop for a real-time product?
- How would you scale evaluation (LegalBench-RAG, RAGTruth-style labelling)?
