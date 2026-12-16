# Agent Arena — live multi-agent debate with an LLM judge

**Repo:** [vvvvvivekkk/agent-arena](https://github.com/vvvvvivekkk/agent-arena) · **Last commit:** Oct 2026 · **Tier:** Strong demo project

## Intro
Two LLM agents debate a motion in real time (PRO vs CON) while a judge agent re-scores after every round and gives a final verdict. Turns stream token by token into the browser.

## Problem / motivation
An experiment in adversarial multi-agent reasoning: disagreement exposes weak claims and hidden assumptions better than a single answer.

## Tech stack
Node.js server (`server.js`), Claude API (`lib/claude.js`), Server-Sent Events, vanilla JS front end, Node test runner (`test/orchestrator.test.js`, `test/server.test.js`), GitHub Pages workflow with a demo mode (`lib/demo.js`, `public/demo-data.js`) so it runs without a key.

## Architecture and flow
Browser opens an SSE stream → `server.js` → `lib/orchestrator.js` runs the round loop: Agent A speaks (streamed), Agent B rebuts (streamed), judge scores the round (PRO/CON split) → events pushed to the UI (thinking → speaking → listening states, scorebar, verdict stamp).

## Strengths
- Streaming multi-agent orchestration with a visible state machine; good product polish (GIFs in README).
- Has tests and a key-free demo mode, so reviewers can try it.

## Limitations
- The judge is the same model family as the debaters, so scoring can be biased; no calibration or human-agreement check.
- No retrieval or citations, so arguments can't be fact-checked.

## Real brief
"Built a real-time multi-agent debate app: two Claude agents argue over SSE streams and a judge agent scores each round, with an orchestrator state machine, tests and a key-free demo mode on GitHub Pages."
**Interview angle:** how to make LLM-as-judge trustworthy (rubrics, position-swap, multiple judges).
