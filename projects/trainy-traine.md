# Trainy (repo: traine) — training-cohort platform with live polls and AI chat

**Repo:** [vvvvvivekkk/traine](https://github.com/vvvvvivekkk/traine) · **Last commit:** Mar 2026 · **Tier:** Solid full-stack (Java) project

## Intro
A platform for running training cohorts: trainers manage tracks, syllabi, sessions and materials, run live polls, and students enrol, vote and chat with an AI assistant. Spring Boot backend, React (Vite + Tailwind) frontend.

## Problem / motivation
Live trainers (like IgniteXT classes) need one place for course structure, quick in-class polls and a Q&A helper, instead of mixing Google Forms, Drive and chat groups.

## Tech stack
Spring Boot (web, security, validation, data-JPA, WebFlux client), MySQL, JWT (jjwt), Lombok; LLM via an OpenAI-compatible endpoint (`openai/gpt-4.1-mini` in config); React + Vite + Tailwind frontend.

## Architecture
- `controller/`: `AuthController`, `AdminController`, `TrainerPollController`, `StudentPollController`, `ChatController`
- `service/`: `AuthService`, `PollService` (largest, ~150 lines), `ChatService`, `DashboardService`
- `model/`: User, Role, Track, Syllabus, Session, Material, Enrollment, Poll, PollOption, PollVote, ChatMessage
- `security/`: JWT provider + filter, `CustomUserDetailsService`
- `exception/`: global handler with typed errors
Flow: login → JWT → role-scoped endpoints; trainer creates a poll for a session → students vote → results aggregate; chat messages go through `ChatService` to the LLM and are stored.

## Strengths
Proper layered Spring architecture, role-based security and a relational domain model. Shows Java/Spring alongside the Python work.

## Limitations
No README; poll results appear to be fetched by request (no WebSocket push); no tests beyond the default context test.

## Real brief
"Built a Spring Boot + React platform for training cohorts with JWT role-based access (admin, trainer, student), live polls, enrolments and course materials, plus an LLM chat assistant via an OpenAI-compatible API."
