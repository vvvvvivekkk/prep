# EduPulse — response-adaptive academic interventions with Random Forest + linear Thompson sampling (repo: edupluse)

**Repo:** [vvvvvivekkk/edupluse](https://github.com/vvvvvivekkk/edupluse) · **Tier:** ⭐ Flagship — best ML + full-stack + documentation combination

## Intro
EduPulse is a learning-analytics system for higher education that decides **which intervention** (practice questions, material, study plan, faculty support) each struggling student should get next, learns from the result, and adapts. It closes the full loop: estimate the student's state → filter by eligibility rules → choose with a contextual bandit → deliver → assess → compute reward → update the policy → reassess.

## Problem / motivation
Colleges usually give every at-risk student the same fixed remedy, and nobody measures whether it worked for *that* student. A response-adaptive policy can learn which intervention helps which kind of student, while rules keep choices safe and explainable for faculty.

## Tech stack
| Layer | Technology |
|---|---|
| Backend | Python, FastAPI, SQLAlchemy, PostgreSQL (SQLite for quick local runs), JWT auth with student/faculty/admin roles |
| ML | scikit-learn Random Forest state model (`ml/state_model.py`, `features.py`, `train.py`, `synthetic.py`), model card |
| Decision engine | eligibility rules, **linear Thompson sampling**, reward evaluation, cycle orchestration (`engine/`) |
| Frontend | React + Recharts (9 screens), Vitest component tests, Playwright end-to-end tests |
| Docs | design with exact formulas, data and model card, API + OpenAPI, testing report, requirements checklist, 8 UML diagrams (Mermaid/PNG/SVG), plain-language explainer |

## Architecture and end-to-end flow
```
Student data → Random Forest state estimate → eligibility rules → linear Thompson sampling
→ intervention delivery → follow-up assessment → reward + response category
→ policy update (new version) → state reassessment → next intervention
```
1. **State estimate:** the Random Forest classifies the student (for example "High Support Need") from academic features and shows probabilities and the indicators behind it.
2. **Eligibility:** rules pick the weakest topic and the allowed interventions (for example, faculty support becomes eligible after 2 consecutive "No Improvement" results).
3. **Selection:** linear Thompson sampling samples from each eligible arm's posterior given the context vector and picks the best; the sampled scores, context and RNG seed are stored, so every decision is reproducible and auditable.
4. **Feedback:** after the activity, a follow-up score produces learning gain, engagement change and reward; the response is categorised.
5. **Update:** posterior parameters update and a **new policy version** is recorded (v1 → v2); state is reassessed.
6. **Faculty view:** state distribution, students needing review, per-decision audit trail, record corrections with reasons. **Admin view:** policy versions, posterior parameters per intervention, tunable α, thresholds, λ and v, editable eligibility rules, users, resources and audit log.

## Evaluation
- **Tests:** 66 backend pytest tests (API, eligibility and model, records/admin, reward, Thompson sampling), 20 frontend component tests, 3 Playwright end-to-end flows.
- **State model (synthetic data):** accuracy 0.71, macro-F1 0.71, ROC-AUC 0.88.
- **Simulation (30 runs × 600 rounds, assumed reward model):**

| Policy | Mean reward | Cumulative regret (mean ± sd) | Ineligible picks |
|---|---|---|---|
| Linear Thompson sampling | 0.261 | **24.3 ± 3.4** | 0 |
| Random eligible | 0.227 | 46.4 ± 1.7 | 0 |
| Fixed rule | 0.185 | 72.5 ± 3.1 | 0 |

LinTS roughly halves regret vs random and cuts it by two-thirds vs a fixed rule, while never picking an ineligible intervention.

## Strengths
- Combines supervised ML, a contextual bandit and hard business rules in one coherent, auditable loop.
- Exceptional documentation and requirement traceability (checklist mapping every brief requirement to evidence).
- Explicit, honest limitations section in the README.
- Reproducible decisions (seeds and context stored), policy versioning and audit log.

## Limitations (stated in the README)
- **All data are synthetic.** Model metrics and the simulation's regret advantage depend on an assumed reward model and are not real-world evidence.
- State labels, thresholds, α and eligibility rules are proposed defaults awaiting project-owner approval.
- The reward is an engineering measure; its link to actual learning is not validated.
- Repo name is misspelt (`edupluse`); rename it to `edupulse`.

## Improved README summary (suggested)
> **EduPulse** decides the next best intervention for each struggling student and learns from the outcome. A Random Forest estimates the student's state, rules decide what's allowed, linear Thompson sampling picks what's most likely to help, and each follow-up score updates a versioned policy. Every decision is reproducible and auditable. In simulation, LinTS had about half the regret of random selection and a third of a fixed rule. FastAPI · PostgreSQL · scikit-learn · React; 66 + 20 tests + Playwright E2E. Synthetic data only.

## Real brief
**Resume bullets**
- Built EduPulse, a response-adaptive intervention system (FastAPI, PostgreSQL, scikit-learn, React) that combines a Random Forest student-state model, rule-based eligibility and linear Thompson sampling with versioned policy updates and reproducible, auditable decisions.
- In a 30-run × 600-round simulation, the contextual bandit reduced cumulative regret to 24 vs 46 (random) and 73 (fixed rule) with zero ineligible picks; shipped with 66 backend tests, 20 component tests, Playwright E2E tests and full design/UML documentation.

**30-second pitch:** "EduPulse picks the next intervention for a struggling student and learns whether it worked. A Random Forest estimates how much support they need, rules decide what's allowed, and a linear Thompson sampling bandit chooses the most promising option. After the follow-up test it updates the policy and logs everything, so faculty can see exactly why a choice was made. In simulation it had half the regret of random choice, and I'm clear in the README that the data are synthetic."

**Likely interview questions:** Why Thompson sampling over UCB or epsilon-greedy? What's in the context vector? How do eligibility rules interact with exploration? How would you validate the reward against real learning outcomes? How would you handle delayed or missing feedback?
