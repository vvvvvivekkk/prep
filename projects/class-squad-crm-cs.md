# Class Squad (repo: CRM-CS) — research-class squad manager

**Repo:** [vvvvvivekkk/CRM-CS](https://github.com/vvvvvivekkk/CRM-CS) · **Last commit:** Dec 2026 · **Type:** real client tool

## Intro
A React app for a teacher who runs research classes in squads of 3–4. Imports Google Form responses (Excel/CSV or live Sheet sync), auto-forms squads by domain, research level and shared free time, plans weekly classes, records attendance, scores and notes, tracks each student's research journey (Joined → Topic picked → … → Published), supports multiple cohorts and exports an Excel report.

## Stack and architecture
React + Vite, oxlint; Google Sheets as database with an Apps Script (`apps-script/Code.gs`) acting as a password-checking server; offline "try without signing in" mode in the browser. Logic in `src/lib/grouping.js` (squad formation), `dates.js`, `io.js` (import/export), `store.jsx`.

## Strengths
Solves a real workflow end to end at zero hosting cost; the auto-grouping algorithm is a nice interview talking point.

## Limitations
Password-only auth through Apps Script; `.env` is committed (it only holds the script URL, but keep `.env` out of git as a habit).

## Real brief
"Built a zero-cost class-management app for a research teacher: Google-Form import, automatic squad formation by topic, level and availability, class planning, attendance and progress tracking, on React + Google Apps Script/Sheets."
