# ⚠️ LEGAL-AI — copy of another author's open-source project

**Repo:** [vvvvvivekkk/LEGAL-AI](https://github.com/vvvvvivekkk/LEGAL-AI) · **Last commit:** Jul 2026 (single commit)

## What it is
A legal-statute retrieval, Q&A and reasoning system: dense (FAISS), BM25 and optional ColBERT indexes, a router that picks direct or graph-assisted retrieval, PDF upload with incremental indexing, a browser UI and a REST API, packaged as a Hugging Face Space (Docker).

## Why it is flagged
This is not vivek's original work:
- `pyproject.toml` names the package `legal-rag` with author **Fan Luo**.
- `README-zh.md` (Chinese) links the original Hugging Face Space `flora-l/Legal-RAG`, a Kaggle notebook and a Colab notebook by the original author.
- The whole codebase arrived in one commit; the English README was rewritten with `author: vvvvvivekkk` in the Space metadata.

The project is Apache-2.0, so copying is allowed, **but** the licence requires keeping attribution and noting changes. Presenting it as your own would be misrepresentation and could be found by any reviewer in a minute.

## Recommended action
1. **Keep it off the resume and portfolio.**
2. Either delete or make it private, or turn it into an honest fork: add at the top of the README "Fork of Fan Luo's Legal-RAG (Apache-2.0); my changes: …", and restore the original author credit.
3. Your own legal RAG work is [LEGAL-AI-PROG](legal-ai-prog.md) and [-hallucination-legal-ai](hallucination-legal-ai.md). Lead with those.
