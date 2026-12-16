# Trajectory Eval CI Gate — grade the path an AI agent took and block regressions in CI

**Repo:** [vvvvvivekkk/Trajectory-Eval-CI-Gate](https://github.com/vvvvvivekkk/Trajectory-Eval-CI-Gate) · **Licence:** MIT · **Tier:** ⭐ Flagship — best evidence of AI-engineering maturity

## Intro
A Python tool (`trajgate`) that grades **every step** of an AI agent's run against a known-good path ("golden"), prices the run in dollars, measures whether the score is stable across repeats, and exits non-zero when the agent regresses, so a GitHub Actions check blocks the pull request. 8 deterministic graders, an optional LLM judge, cost budgets and flakiness tracking; 182 tests; 2 runtime dependencies; CI costs $0.

## Problem / motivation
Output-only tests miss two expensive failures:
- **The lucky agent:** right answer by accident, after wrong tool calls, an invented argument and a skipped safety check (for example, refunding without checking eligibility).
- **The silent regression:** the agent gets 30% worse or more expensive after a prompt "improvement", and nobody notices because the answers still look fine.

## Tech stack
Python 3.10+, YAML goldens, JSON traces and baseline, pytest (182 tests), GitHub Actions workflow (`trajectory-gate.yml`), Makefile, HTML/Markdown reports. Two agents: a scripted offline demo agent (free, deterministic CI) and a real LLM agent (Anthropic or OpenAI over raw HTTP, no SDK) in `real_agent/`.

## Architecture and end-to-end flow
`trajgate/`: `runner.py` → `adapters.py` (load traces from your own agent) → `graders.py` → `judge.py` (optional) → `pricing.py` → `gate.py` (compare with `baselines/baseline.json`) → `report.py` → `cli.py`; `induct.py` drafts goldens from runs you liked; `schema.py`, `config.py`.
1. Run each golden task (5 repeats by default) and capture the trajectory: tool calls, arguments, outputs, tokens.
2. Score with weighted graders: `outcome` 0.40, `tool_selection` 0.20, `arg_quality` 0.10 (arguments grounded in tool output, not invented), `order` 0.10, `efficiency` 0.10, `redundancy` 0.10, `recovery` 0.05, `safety` 0.05; `judge` 0.0 and off by default.
3. Apply **hard rules** that veto regardless of score: `forbidden_tools`, `critical_tools`, `must_precede` ordering, `arg_rules` (for example `issue_refund.amount <= 120`).
4. Accept **multiple correct routes** per golden so a valid alternative path isn't punished.
5. Report the **median** across repeats with the spread, and flag unstable tasks.
6. **Gate** against the git-tracked baseline: block on safety hard fail, task drop > 0.05, pass→fail flip, a new lucky pass, newly unstable tasks, suite average drop > 0.02, token or dollar cost increase > 25%, tool calls > 30%, or exceeding a golden's absolute budget; *warn* (not block) on new tasks and pre-existing problems.

## The headline result
`refund_happy`: the regressed agent skipped `check_refund_eligibility` but still gave the right answer. Answer score 1.00, overall 0.929, and the gate says **HARD-FAIL** because a critical check was skipped and a precondition broken. Early versions only docked 0.029 points for this, which led to the hard-rule design.

## Features
7 example goldens (refunds, billing dispute, order lookup with recovery, two-route order status, KB password reset, flaky lookup) · flakiness report · dollar and token budgets with strict pricing config · `induct` to draft goldens · plug-in adapter for your own agent's traces · sample blocked report (HTML/MD) · 11 teaching docs from concepts to "talking about it".

## Strengths
- Deep, original thinking about evaluation design: hard vetoes vs soft scores, multiple valid routes, median not best, regressions not absolute badness ("a gate that blocks everything gets disabled within a week").
- Deterministic, model-free graders for merge decisions; LLM judge only where assertions can't reach.
- Extensively tested (182 tests) and honest about limits.

## Limitations (as the README states)
- Someone still has to write goldens; `induct` only drafts the observable parts.
- Grounding catches invented values, not wrong-but-real ones (right amount, wrong order).
- `outcome` is assertion-based; open-ended answers need the judge.
- The real agent is tested in CI against a scripted model (no API key in CI); prices in config go stale.

## Improved README summary (suggested)
> Output tests ask "was the answer right?" Trajectory Eval CI Gate asks "was the *path* right, did it cost more, and is it stable?" It grades each tool call against goldens with 8 deterministic graders, enforces hard safety rules, tracks cost and flakiness, and fails your PR when the agent gets worse. Offline, $0 CI, 182 tests.

## Real brief
**Resume bullets**
- Built an agent-evaluation CI gate that grades full tool-call trajectories with 8 deterministic graders (outcome, tool selection, argument grounding, order, efficiency, redundancy, recovery, safety), hard safety vetoes and multi-route goldens, failing PRs on quality, cost (>25%) or stability regressions.
- Added repeat-run flakiness tracking (median + spread), dollar/token budgets, an optional LLM judge, golden drafting from traces, and a real Anthropic/OpenAI agent; 182 tests, zero-cost offline CI on GitHub Actions.

**30-second pitch:** "Most agent tests only check the final answer, so an agent that refunds money without checking eligibility still passes. My CI gate grades every step against a golden path, has hard rules like 'eligibility must be checked before a refund', tracks cost and flakiness across repeats, and blocks the PR when anything gets worse."

**Likely interview questions:** How do you choose grader weights? How do you handle non-determinism? Why keep the LLM judge off by default? How would you scale golden creation? How does this compare to LangSmith/Braintrust-style evals?
