# Hoppo — college-scoped delivery and student networking platform

**Repo:** [vvvvvivekkk/hoppo](https://github.com/vvvvvivekkk/hoppo) · **Last commit:** 2026 · **Tier:** ⭐ Flagship — the strongest pure software-engineering project

## Intro
Hoppo lets verified students order from registered shops near their campus while other students deliver those orders between classes. Everything is walled off per college: a student at one college never sees another college's shops, riders, chats or posts. It is a TypeScript monorepo with a NestJS API, two Next.js consoles (shop dashboard, admin console) and an Expo React Native student app, all built from a written SRS whose requirement IDs (`FR-DLV-04`, `NFR-S-02`, `C-2`) appear in the code.

## Problem / motivation
Students on large Indian campuses can't easily get food or supplies from nearby shops, and delivery apps often don't cover campus addresses well. Fellow students already move around campus all day, so they can earn by delivering. The hard parts are trust (only verified students, only shops near campus), fairness (one rider per task) and isolation between colleges.

## Tech stack
| Layer | Technology |
|---|---|
| Monorepo | pnpm workspaces |
| API | NestJS monolith (REST + WebSocket), Prisma, PostgreSQL + **PostGIS**, Redis, object storage |
| Web consoles | Next.js shop dashboard (counter tablet) and admin console |
| Mobile | Expo React Native student app |
| Shared code | `packages/shared` (fee calculation, task state machine, money, geo) and `packages/api-client` (typed HTTP client) |
| Infra | docker-compose for Postgres, Redis and object storage; OpenAPI docs (disabled in production); liveness/readiness health checks |
| Tests | 53 spec files plus a Python harness of end-to-end and race-condition tests (`apps/api/test/`) |

## Architecture and end-to-end flow
API modules: `auth`, `users`, `verification`, `shops`, `catalog`, `geocoding`, `orders`, `dispatch`, `rider`, `otp`, `wallet`, `chat`, `audit`, `storage`, `health`, with global guards and a `common/tenant` scope helper.
1. **Onboarding:** a student signs up with a college email; the college admin verifies them (unverified students see a locked-out state).
2. **Shop registration:** the owner drops a map pin; PostGIS measures the **geodesic** distance to campus, and only shops inside the radius (3 km default) can be approved. The admin queue shows the distance against the limit, whether the pin was adjusted from the geocoder, and FSSAI licence status for food shops.
3. **Ordering:** the student orders from the catalog; fees come from `packages/shared` so client and server always agree; all money is stored as integer paise.
4. **Dispatch:** scheduled jobs broadcast the task to riders when the remaining preparation time drops below a threshold (so the rider arrives as the food is ready), expire acceptance windows and idle out work mode after two hours.
5. **Assignment:** first-accept wins through a single atomic `UPDATE … WHERE rider_id IS NULL`; zero rows changed means "already taken".
6. **Handover:** OTP-verified pickup and delivery; wallet, payouts and refunds; audit log of admin decisions.
7. **Shop dashboard:** order alerts that repeat every 8 seconds and detect when the browser has blocked audio, showing a "turn on sound" prompt instead of failing silently.

## Key engineering decisions (each has an ADR in `docs/decisions.md`)
- **Race-free assignment (ADR-001):** no read-then-write, no Redis lock as the source of truth. Stress test: 5 riders racing one task for 30 rounds gives exactly one winner every time, with HTTP responses and DB agreeing (`race-stress.py`). Similar race tests cover OTP caps, payouts, refunds, wallet spend, sweeps and admin decisions.
- **Geodesic distance via PostGIS (ADR-002):** one SQL function is the only authority for the radius rule; a fast approximation exists only for display.
- **Timers, not buttons (ADR-005):** the dispatcher runs on scheduled jobs; the SRS gap is recorded in `docs/srs-resolutions.md`.
- **Opening hours in the college's IANA timezone:** found a real bug where a shop showed closed because the dev machine was in Asia/Taipei, and the tests shared the bug because they built host-relative dates.
- **Money as integer paise.**
- **Tenant isolation is reviewable:** every Prisma query either spreads `tenant.scope(user)` or calls `tenant.assertSameTenant`.
- **Guards are global; endpoints opt out with `@Public()`**, so forgetting a decorator is safe by default.
- A route checker compares every client path against the served OpenAPI document.

## Status
Phases 1A–1E done (monorepo and data model, auth and tenancy, shop registration and catalog, ordering and dispatch with OTP handover, shop dashboard and admin console). 1F (student mobile app) is next; chat, community board, ratings and analytics are later phases.

## Strengths
- Requirements traceability from SRS to code, with written resolutions where the SRS contradicts itself.
- Correctness under concurrency proven by stress tests, not assumed.
- Real-world details (geodesic distance, time zones, browser autoplay rules, integer money) that show senior-level judgement.
- Excellent README that explains *why*, in plain language.

## Limitations
- Not launched; no real users or load testing yet. Mobile app still in progress.
- Admin two-factor auth not enabled yet (the login page says so).
- Licence is "Private, all rights reserved" while the repo is public; decide which you want.

## Improved README summary (suggested)
> **Hoppo** — campus delivery by students, for students. Verified students order from shops within 3 km of campus; other students deliver between classes. Multi-tenant by college. NestJS + Prisma + PostGIS API, Next.js shop and admin consoles, Expo app, shared business rules in one monorepo. Race-free first-accept dispatch (stress-tested: 5 riders × 30 rounds, always one winner), geodesic radius checks, time-zone-correct opening hours, integer-paise money, OTP handovers.

## Real brief
**Resume bullets**
- Architected Hoppo, a multi-tenant campus delivery platform (NestJS, Prisma, PostgreSQL/PostGIS, Redis, Next.js, Expo) in a pnpm monorepo with business rules shared between server and clients.
- Implemented race-free first-accept rider assignment with a single atomic SQL update, verified by stress tests (5 concurrent riders × 30 rounds, exactly one winner), plus race tests for payouts, refunds, wallet spend and OTP limits.
- Enforced tenant isolation, PostGIS geodesic radius validation, IANA-timezone opening hours and integer-paise money; traced every feature to SRS requirement IDs with ADRs for key decisions.

**30-second pitch:** "Hoppo is campus delivery where students are the riders. The interesting part is correctness: when two riders tap Accept 40 milliseconds apart, only one can win, so assignment is one atomic SQL statement, and I stress-tested it. Shops must be within 3 km measured on a curved earth with PostGIS, opening hours follow the college's time zone, and every query is scoped to the student's college."

**Likely interview questions:** Why not a Redis lock for assignment? How do you test race conditions? How is tenant isolation enforced and audited? Why a monolith instead of microservices? How would you scale the dispatcher timers across instances?
