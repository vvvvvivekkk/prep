# AI Travel Agent — local LLM with voice and memory

**Repo:** [vvvvvivekkk/travel_agent_ai](https://github.com/vvvvvivekkk/travel_agent_ai) · **Last commit:** Mar 2026 · **Tier:** Small project

## Intro
A Streamlit travel assistant that runs on a local Ollama `mistral` model, so no API keys are needed. It keeps conversation memory in ChromaDB and supports voice in (SpeechRecognition) and voice out (gTTS).

## Flow
Streamlit UI (text or recorded audio) → `utils/audio_utils.py` speech-to-text → `memory/memory_store.py` fetches related past turns from Chroma → prompt sent to Ollama at `localhost:11434` (`utils/ollama_client.py`) → reply shown and spoken.

## Strengths
Privacy-friendly local inference; simple but complete voice loop; long-term memory via vector store.

## Limitations
Speech-to-text uses Google Web Speech (not fully offline). No streaming output. The repo commits `chroma_db/`, `__pycache__` and `response.mp3`; add them to `.gitignore`. No tool use (flights, maps), so plans are LLM text only.

## Real brief
"Built a local-first travel assistant on Ollama (Mistral) with ChromaDB conversation memory and a voice loop (STT + gTTS) in Streamlit."
