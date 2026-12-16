# PDF ChatBot — multi-PDF RAG with Mistral

**Repo:** [vvvvvivekkk/pdf-chatbot](https://github.com/vvvvvivekkk/pdf-chatbot) · **Last commit:** Jun 2026 · **Tier:** Good starter RAG project

## Intro
A Streamlit app to upload one or more PDFs and chat with them. Retrieval runs on ChromaDB with HuggingFace MiniLM embeddings; answers come from Mistral (`mistral-small-latest`) through LangChain.

## Tech stack
LangChain 0.3, Mistral AI, `all-MiniLM-L6-v2`, ChromaDB, PyPDF + pdfplumber, Streamlit, fpdf2.

## Flow
PDF upload → chunking → embeddings → Chroma (cached per file) → history-aware retriever → Mistral → answer with file + page sources. `eval.py` runs a small retrieval check (test questions with gold substrings, top-k = 8) and `check_db.py` inspects the store.

## Features
Multi-PDF chat, per-document filter, conversational memory, one-click 5-section summary exported as PDF, vector-store caching, source attribution, dark UI, devcontainer.

## Strengths
- Has a retrieval eval script, which most starter RAG projects skip.
- Source citations and caching are practical touches.

## Limitations
- Eval is substring matching on a handful of questions; no recall@k or answer-faithfulness metric.
- Dense-only retrieval (see hybrid-retrieval-lab for the upgrade).
- README has a placeholder LinkedIn link and stray numbers in the setup block.

## Real brief
"Built a multi-PDF RAG chatbot (LangChain, ChromaDB, MiniLM, Mistral, Streamlit) with history-aware retrieval, page-level citations, per-document filtering, cached vector stores and a retrieval eval script."
