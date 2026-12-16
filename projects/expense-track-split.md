# Split Four Ways — Google-Sheets-backed expense splitter

**Repo:** [vvvvvivekkk/expense-track-split](https://github.com/vvvvvivekkk/expense-track-split) · **Last commit:** Dec 2026 · **Tier:** Small, practical tool

## Intro
A shared expense splitter for a group of four. The static `index.html` is deployed to Vercel or Render; data lives in the owner's Google Sheet behind a Google Apps Script web app (`Code.gs`, ~650 lines).

## Flow
Browser → `fetch()` → Apps Script `/exec` (optional token) → Sheet tabs People / Expenses / Settings. The page re-reads every ~10 seconds so everyone sees updates. Expenses carry category, date and multiple line items; there is a month filter and a by-category breakdown.

## Strengths
Zero-server, zero-cost architecture with a clear reason for the Apps Script gatekeeper (credentials never in the browser). Excellent setup README.

## Limitations
Polling instead of push; a shared token is weak auth; the four names are hard-coded in the seed data.

## Real brief
"Built a serverless expense splitter: static front end on Vercel, Google Apps Script API as a credential-holding gatekeeper, Google Sheets as the database."
