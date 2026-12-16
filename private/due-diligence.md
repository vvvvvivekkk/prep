# due-diligence — product validation engine on Claude Code 🔒

**Repo:** [vvvvvivekkk/due-diligence](https://github.com/vvvvvivekkk/due-diligence) (private) · **Last commit:** Oct 2026 · **Type:** agent workflow / consulting tool

A Claude Code project that validates a product (software, server, AI system or hardware) from links and files, writes a report, and drafts LinkedIn and Threads posts that go live **only after you approve them**.

**Flow:** intake and extraction (`scripts/extract.py`, or Claude in Chrome for login/JS pages) → five parallel sub-agent reviews with their own skills (software: code, architecture, security, "is the AI real?"; hardware: TRL, BOM, certifications; patent analyst: claim charts and prior art, not legal opinion; PMF analyst: surveys, Sean Ellis 40% test, competitors) → `report-writer` (markdown + PDF) → `content-writer` drafts → approval → publish via APIs or copy-paste. Commands: `/validate`, `/new-client` (scope email, document request list, templates, fee), `/post`. Optional tools: gitleaks, cloc, pandoc, tesseract.

**Strengths:** human approval gate before anything is published; well-structured multi-agent design.
**Limitations:** reports are only as good as the inputs; no sample report committed (only `cases/_example`).
**Brief:** "Designed a Claude Code multi-agent due-diligence workflow (software, hardware, patent and PMF reviewers) that produces validation reports and approval-gated social posts."
