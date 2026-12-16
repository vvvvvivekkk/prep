# Eye-Controlled Mouse

**Repo:** [vvvvvivekkk/eye_controlled_mouse](https://github.com/vvvvvivekkk/eye_controlled_mouse) · **Last commit:** Dec 2025 · **Tier:** Small CV project

## Intro
An assistive tool that moves the cursor with eye movement and clicks with a left-eye blink, from a webcam or a phone used as an IP camera.

## Stack and flow
OpenCV for capture, MediaPipe Face Mesh landmarks for the eyes, PyAutoGUI for the cursor (79 lines in `main.py`). Frame → face landmarks → right-eye landmark scaled to screen coordinates → cursor move; left-eye lid distance below a threshold → click. Esc quits.

## Strengths
Accessibility use case; real-time; works with a phone camera.

## Limitations
No calibration, smoothing or sensitivity settings; blink threshold is fixed; README says "OpenCV eye detection" but the work is done by MediaPipe.

## Real brief
"Built a hands-free mouse for users with limited mobility using MediaPipe Face Mesh: eye landmarks drive the cursor and blinks trigger clicks in real time."
