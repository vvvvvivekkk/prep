# PF Sahay — EPF claim-rejection copilot (in progress)

**Repo:** [vvvvvivekkk/PF_Sahay](https://github.com/vvvvvivekkk/PF_Sahay) · **Last commit:** Nov 2026 · **Built for:** Indiathon 2026 (E-Cell IIIT Bhubaneswar × LearnApart, 14-day MVP challenge) · **Status:** datasets and plan only, no app code yet

## Intro
PF Sahay is planned as an AI copilot that diagnoses why an Employees' Provident Fund (EPF) claim was rejected and generates the paperwork to fix it: employer correction letters, EPFiGMS grievances, RTI applications and Joint Declaration checklists.

## Problem / motivation
EPF claim rejections in India come with terse remarks that ordinary employees can't decode, and fixing them means knowing which circular applies and which form to file.

## What exists today
- `datasets/epfo_circulars/` — scraped EPFO circular metadata for 2019–2027 plus OCR of first pages
- `datasets/circular_pdfs/` — key source PDFs (Aadhaar seeding correction, Joint Declaration simplification, DPDP Rules 2025) with a manifest
- `datasets/joint_declaration/` — acceptable documents and JD categories as JSON
- `datasets/rejection_remarks/taxonomy_v1.yaml` — a 10-code root-cause taxonomy for rejection remarks
- `docs/IMPLEMENTATION_PROMPT.md` — the build plan

## Planned tech stack and flow
Next.js frontend, FastAPI backend, deterministic classifier, LLM explanation, Jinja2 → PDF templates.
1. Capture rejection text or a screenshot (OCR)
2. Strip PII (Aadhaar, PAN, bank, mobile, UAN) before anything leaves the server
3. Classify the remark into one of 10 root-cause codes with rules
4. Explain in plain language, citing only supplied circular chunks
5. Render ready-to-submit PDFs

## Strengths
- Strong problem choice with a real user base and a clear privacy stance (PII stripped first, never asks for UAN passwords).
- Good data groundwork: a curated corpus and a root-cause taxonomy before any code.
- Rules-first classification with LLM only for explanation keeps it auditable.

## Limitations
- No application code is in the repo yet, so it can't be demoed.
- Circular data will go stale and needs a refresh job.

## Real brief
Only claim what exists: "Designed PF Sahay for Indiathon 2026 and built its data layer: a corpus of EPFO circulars (2019–2027), a 10-code rejection-remark taxonomy, and Joint Declaration document rules, for a planned rules-plus-RAG copilot." Finish the MVP before putting it on a resume as a product.
