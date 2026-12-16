# Weed Detection for Crops — onboard drone vision

**Repo:** [vvvvvivekkk/weed-dejection-for-crop](https://github.com/vvvvvivekkk/weed-dejection-for-crop) · **Last commit:** Oct 2026 · **Tier:** Strong research-style CV project (results pending)

## Intro
A small, offline-capable YOLO pipeline that detects weeds vs crop plants in drone images, designed for edge hardware (Jetson Orin Nano, Raspberry Pi 5) and focused on **domain shift**: a model trained on one field failing on another field or later in the season.

## Problem / motivation
Field models can drop from roughly 91% to 45% mAP on the same field within a season (cited in the README). The repo tests the claim that few-shot fine-tuning on ~25 labelled images from the new field beats unsupervised adaptation, on sub-$250 hardware.

## Tech stack
Ultralytics YOLO11 (n/s), Python, Colab notebook, YAML dataset configs (USU corn, synthetic), export for edge devices.

## Pipeline
`get_usu_corn.py` / `make_synthetic.py` → `prepare_data.py` (YOLO format) → `train.py` → `evaluate.py` (per-class mAP) → `fewshot_finetune.py` → `benchmark_domain_shift.py` writes a CSV + plot of **mAP50 vs number of target-field labels** → `export.py` for Jetson/Pi → `predict.py`. Package code in `weeddet/` (data, viz).

## Strengths
- A clear, testable research question and the experiment that answers it.
- Edge-deployment focus, plain-English glossary, reproducible configs.

## Limitations
No trained weights or result numbers committed yet, so the thesis figure doesn't exist in the repo. Repo name has a typo ("dejection").

## Real brief
"Built a YOLO11 weed-detection pipeline for drone imagery aimed at Jetson/Raspberry Pi, with a benchmark that measures cross-field domain shift and how few-shot fine-tuning (mAP50 vs label budget) recovers accuracy." Add the curve and numbers before using it in interviews.
