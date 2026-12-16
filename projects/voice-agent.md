# Voice Agent (CLI)

**Repo:** [vvvvvivekkk/voice--agent](https://github.com/vvvvvivekkk/voice--agent) · **Last commit:** Oct 2026 · **Tier:** Small, teaching-style project

## Intro
A command-line voice assistant: type or speak, an LLM replies, and the reply is read aloud. `llm.py` exposes one `ask()` function with Claude, OpenAI or Gemini behind a `PROVIDER` setting.

## Flow
Ears (keyboard or SpeechRecognition mic) → loop appends to short-term memory → `ask()` with system prompt → reply saved to memory → pyttsx3 speaks it offline. `docs/ARCHITECTURE.md` and `docs/REQUIREMENTS.md` document the design.

## Strengths
Clean provider abstraction and good docs; easy to teach from.

## Limitations
No streaming, interruption or wake word; memory is an in-process list.

## Real brief
Use as a teaching example (fits the AI-trainer work), not as a headline project.
