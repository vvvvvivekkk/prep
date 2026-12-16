# Chemora Extract — chemistry PDF → chemical structures & reactions (human-in-the-loop)

**Repo:** [vvvvvivekkk/chemora-pipeline](https://github.com/vvvvvivekkk/chemora-pipeline) · **Last commit:** Nov 2026 · **Tier:** Strong applied-AI project with honest benchmarking

## Intro
Reads a chemistry PDF (paper, patent, lab report), finds chemical structure drawings and reaction schemes, converts them to SMILES, and puts each one on an editable Ketcher canvas where a chemist confirms or fixes it, then exports the reviewed set as CSV. Deployable as a Hugging Face Streamlit Space.

## Problem / motivation
Chemical knowledge in PDFs is locked in images. Optical chemical structure recognition (OCSR) models are never 100% accurate, so the product is built around fast human review rather than pretending to be fully automatic.

## Tech stack
Python 3.9, PyTorch 1.13 (CPU), OpenChemIE (MolScribe for molecules, RxnScribe for reactions), optional DECIMER engine, RDKit validation, PyMuPDF + Poppler page rendering, Streamlit + streamlit-ketcher canvas, conda env, Colab notebook. Config via env vars (engine, max pages, DPI, device, low-confidence threshold, crop padding).

## Architecture and flow
`pipeline/pdf_utils.py` (render pages at 300 DPI) → `molecule_engine.py` / `reaction_engine.py` (detect + read) → `validate.py` (RDKit parse, confidence flags, cleanup of false positives such as journal logos) → `orchestrator.py` → `app.py`: original page on the left, extracted structures on the right (✅ valid / ⚠️ unparseable), edit on canvas → Apply, add missed SMILES per page, export CSV. `bench/benchmark.py` + `bench/evaluate.py` score against hand-built answer keys; `bench/scoreboard.md` logs each commit's score.

## Measured accuracy
- **Synthetic benchmark (47 molecules, 22 cases):** 35/47 exact (74%); strong on drugs, heteroatoms, abbreviations and R-groups; weak on cages, macrocycles, metal complexes and heavy stereochemistry (paclitaxel 0/1).
- **Real papers (4 open-access Beilstein J. Org. Chem. papers):** roughly 45% exact on figures graded by eye in the README. Failure modes documented (stacked CF₂ drawn as C with F₂ loses the fluorines; printed `*` stereocentre marks read as R-groups).
- **Scoreboard on bjoc-20-228 with an answer key:** structures exact improved commit by commit from 26/52 (50%) to **44/52 (84.6%)**, reactions from 2/10 to 7/10, zero structure false positives.
- `docs/FAILURE_LOG.md` and `DAILY_LOG.md` record what didn't work.

## Strengths
- Human-in-the-loop design justified by measurement.
- Per-commit benchmark scoreboard: a real evaluation-driven development loop.
- Clear failure analysis and next steps (fine-tune MolScribe on publisher styles, add DECIMER as a second engine and flag disagreements).

## Limitations
- Older pinned stack (Python 3.9, torch < 2) because of OpenChemIE; CPU is slow (~15–30 s per page).
- Answer key covers only one paper; the other real-paper numbers are eyeballed.
- Model licences need checking for commercial use (`docs/LICENSES.md`).

## Real brief
**Resume bullets**
- Built a human-in-the-loop pipeline that extracts chemical structures and reactions from PDFs (OpenChemIE/MolScribe/RxnScribe, RDKit, Streamlit + Ketcher) and exports reviewed SMILES.
- Set up an answer-key benchmark with a per-commit scoreboard and raised exact structure recognition on a real journal paper from 50% to 84.6% (reactions 20% → 70%) with zero false-positive structures.
**Interview angle:** why "98% automatic" was not reachable and how the review canvas turns a 75–85% model into a 100% correct dataset.
