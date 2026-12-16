# Python Fun World (repo: python-interpreter) — Python for a 5-year-old

**Repo:** [vvvvvivekkk/python-interpreter](https://github.com/vvvvvivekkk/python-interpreter) · **Last commit:** Nov 2026 · **Tier:** Impressive and unusual

## Intro
An interactive Python playground for weekly 20-minute one-to-one lessons with a 5-year-old over Zoom/iPad, with a robot mascot that speaks, 8 weekly lessons, 10 missions, 20 "guess the output" puzzles and a teacher mode.

## The technical core
A **hand-written Python subset interpreter in TypeScript** (`lib/python/`: tokenizer 130 lines, parser 313, tree-walking interpreter 271, builtins, errors; ~1,050 lines). No `eval`, no Pyodide or Brython, works under a strict CSP and offline. Missions are checked against the **AST**, not output strings, so they can't be gamed.

## Other features
Next.js app; Pixi mascot (SVG, 6 states, Web Speech API voice); treasure-chest variable visualiser; typewriter terminal; 15+ sounds synthesised with Web Audio (no audio files); printable worksheet PDFs (`worksheetPdf.ts`); progress in local storage; PWA installable to iPad.

## Strengths
Writing a tokenizer, parser and interpreter is real compiler work, and the product is designed around a real learner.

## Limitations
Only a teaching subset of Python. Teacher PIN is hard-coded (1234). No tests for the interpreter; add a test suite of Python snippets with expected output.

## Real brief
"Wrote a Python-subset interpreter (tokenizer, parser, tree-walking evaluator) in TypeScript to power an offline PWA that teaches Python to young children, with AST-checked missions, voice and a variable visualiser."
