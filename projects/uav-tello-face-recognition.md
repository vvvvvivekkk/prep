# UAV — Tello drone + live face recognition (YOLO26)

**Repo:** [vvvvvivekkk/UAV](https://github.com/vvvvvivekkk/UAV) · **Last commit:** Dec 2026 · **Context:** CCU UAV course practical exam · **Tier:** Good applied CV + robotics project

## Intro
Fly a DJI Tello from a laptop using only its live camera, recognise which team member is standing at the end of the route, and save a photo with name, box and raw confidence. Also holds the course's YOLO26 training work.

## Stack
Python, Ultralytics YOLO26 (`yolo26n.pt`), djitellopy-style control, OpenCV GUI, Windows setup script.

## Flow
`setup.bat` (one venv) → join Tello Wi-Fi → `exam/drone_check.py` self-test (connection, commands, video, recognition → READY TO FLY) → `exam/flight_console.py`: live video with per-face boxes (`vivek 0.97` / `other person`), battery/height/temperature, keyboard flight controls with hover on release and an emergency stop → **auto-save** when the same member is seen 3 frames in a row at ≥ 0.80 confidence, keeping the clearest frame and re-reading the file to verify the save. Training tools: `extract_frames.py`, `auto_label.py`, `split_dataset.py`, `train.py`, `make_report.py`; a `chair-table` detection dataset from coursework.

## Strengths
Real hardware, real-time inference and careful safety and robustness details (debounced recognition, verified saves, emergency key).

## Limitations
Face "recognition" is a detector trained per person, so it only knows the team members it was trained on. Large repo with committed weights, runs and dataset files.

## Real brief
"Built a laptop flight console for a DJI Tello that runs a custom-trained YOLO26 model on the live camera to recognise team members, with debounced auto-capture, telemetry and safe manual controls; also built the frame-extraction, auto-label and training pipeline."
