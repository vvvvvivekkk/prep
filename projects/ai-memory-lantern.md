# AI Memory Lantern 回憶燈籠 — old photo + grandparent's voice → memory film

**Repo:** [vvvvvivekkk/ai-memeory-lanter](https://github.com/vvvvvivekkk/ai-memeory-lanter) · **Last commit:** Dec 2026 · **Context:** CCU *Introduction to Multimedia Technology* (115-1), Group 5 (Vivek, Logesh, Praney, Yang Zheng-Wen, Huang Shih-Kai) · **Tier:** Strong team multimedia project

## Intro
A grandparent looks at an old photo and talks about it. Lantern listens, asks gentle follow-up questions, writes a short story from their words, and renders a memory film (moving photo, their voice, music) for a family "Lantern Wall" or a printed card. Runs on a laptop at zero cost.

## Problem / motivation
Family stories disappear with older generations, and recording them is awkward. A guided, voice-first flow makes it easy for elderly users.

## Tech stack
FastAPI backend, React 19 + Vite + Tailwind frontend, Whisper (speech-to-text), Ollama `qwen2.5:3b` for story writing (a Gemini service also exists in `gemini_llm.py`), FFmpeg for video, TTS and music generation services, Windows one-click scripts (`setup.bat`, `run.bat`, `install_ollama.bat`).

## Architecture and flow
`routes/upload` (photo + year/place/people) → `routes/transcribe` → `services/whisper_asr.py` → `routes/session` / `routes/story` with the local LLM → `services/image_proc.py` (photo motion) + `tts.py` + `music_gen.py` → `services/video_render.py` (FFmpeg) → `routes/render`, `routes/tiles` for the Lantern Wall.

## Strengths
- Thoughtful, human-centred use case with a full multimodal pipeline (ASR → LLM → TTS → video).
- Fully local and free; clear README with a mermaid flow, tests section and troubleshooting.

## Limitations
- 3B local model limits story quality, especially in Mandarin or Taiwanese.
- Team project: be specific in interviews about which parts you built.

## Real brief
"Co-built (team of 5) a local, zero-cost app that turns an old photo and a grandparent's spoken memories into a short film: Whisper transcription, a local Qwen 2.5 story writer, TTS, generated music and FFmpeg rendering behind a FastAPI + React app."
