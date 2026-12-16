# aist — agent-friendly CLI for AI security testing (TypeScript)

**Repo:** [vvvvvivekkk/aist](https://github.com/vvvvvivekkk/aist) · **Last commit:** Mar 2026 · **Tier:** Interesting, but check authorship before claiming

## Intro
A TypeScript CLI foundation for security testing of AI-powered web apps. Commands: `doctor`, `intercept record` (record request/response pairs, redirect hops, cookie jars and browser storage into a reusable session artifact, secrets redacted by default), `recon crawl` (depth-limited crawl with session history) and `recon browser` (Playwright session that maps UI actions to backend integrations such as APIs, MCP-like traffic and vector-store calls). Also `analyze-artifact` (passive analysis) and `active-verify`.

## Tech stack
TypeScript, Node, Playwright, layered config (defaults → `aist.config.json` → `AIST_*` env vars), unit tests next to every module (`*.test.ts`), secret redaction module.

## Strengths
Artifact-first design (record once, reuse for passive analysis and authenticated replay); tests for each command; secrets redacted by default.

## ⚠️ Authorship note
Every commit in this repo is by **`autonomic-developer[bot]`**, and the PR body file (`.pr_body.md`, "Closes #59") suggests it was built by an autonomous coding agent working through issues. If that's your agent setup, the honest story is "I designed the spec and ran an autonomous coding agent to build it", which is itself interesting. Don't present the code as hand-written. Also use it only against systems you are authorised to test.

## Real brief
"Specified and supervised an autonomous-agent build of a TypeScript/Playwright CLI for AI-application security reconnaissance: traffic interception artifacts with secret redaction, crawl and browser recon that maps UI actions to API, MCP and vector-store calls."
