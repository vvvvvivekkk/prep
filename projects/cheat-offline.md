# Cheat Offline — offline study LLM (guide)

**Repo:** [vvvvvivekkk/cheat-offiline](https://github.com/vvvvvivekkk/cheat-offiline) · **Last commit:** Oct 2025 · **Status:** README + Colab link only

## Intro
A guide for fine-tuning a small model on your own course material and running it fully offline: extract text from PDFs/DOCX/PPTX → auto-generate Q&A pairs → LoRA fine-tune `Qwen2.5-0.5B-Instruct` with Unsloth (4-bit) → export GGUF Q4_K_M (~350 MB) → run in PocketPal, llama.cpp, MLC Chat, LM Studio or Ollama.

## What's in the repo
Only the README and a tarball that holds another README and an empty `.git`. The notebook lives in Google Colab, not in the repo.

## Limitations
The name and framing ("cheat", "no internet during the exam") will read badly to recruiters and universities. Add the notebook to the repo and reframe it as "offline course-tutor LLM".

## Real brief
If the notebook is committed: "Built a Colab pipeline that turns course notes into a synthetic Q&A set, LoRA-fine-tunes Qwen2.5-0.5B with Unsloth and exports a 350 MB GGUF model that runs offline on phones."
