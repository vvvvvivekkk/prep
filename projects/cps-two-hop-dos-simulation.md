# CPS two-hop network DoS simulation

**Repo:** [vvvvvivekkk/cps-two-hop-network-dos-simulation](https://github.com/vvvvvivekkk/cps-two-hop-network-dos-simulation) · **Last commit:** Mar 2026 · **Tier:** Good academic/systems project

## Intro
A full-stack FastAPI simulator for transmission scheduling in remote state estimation for a cyber-physical system (CPS). Five sensors send readings over two hops (sensor → relay → estimator) while DoS attacks drop, delay or flood packets. A Kalman filter estimates state, and an adaptive scheduler picks which sensor transmits each step.

## Problem / motivation
In CPS (power grids, industrial control), estimators depend on wireless links that attackers can jam. The question is how to schedule limited transmissions so estimation error stays low under attack.

## Tech stack
FastAPI, NumPy, SciPy, Pydantic, SQLite, HTML + Tailwind + Chart.js dashboard, background simulation thread.

## Architecture and flow
- `simulation/kalman.py` — scalar Kalman filter (predict/update)
- `simulation/network.py` — two-hop link model with a 50-packet relay buffer and attack profiles (drop, delay, bandwidth flood) plus drop/delay-based DoS detection
- `simulation/scheduler.py` — picks the sensor with the highest adaptive weighted estimation error (error × priority × delivery history)
- `simulation/engine.py` — runs the loop in a background thread and logs to SQLite
- `api/routes.py` — `POST /start_simulation`, `/stop_simulation`, `GET /network_status`, `/attack_status`, `/estimation_data`, `/network_metrics`, `/logs`
- `static/` — live dashboard polling the API

## Strengths
- Turns a control-theory concept into an interactive, observable system.
- Clean module split (estimator, network, scheduler, engine).
- Configurable attack profiles through the API.

## Limitations
- Scalar (1-D) Kalman filter only; no multi-dimensional state.
- Detection is threshold-based; no comparison against baseline schedulers (round-robin, random) in the repo.
- No tests or recorded experiment results.

## Real brief
- Built a FastAPI simulator of two-hop CPS remote state estimation under DoS attacks (drop, delay, flood) with a Kalman-filter estimator, an error-weighted adaptive transmission scheduler, SQLite logging and a live Chart.js dashboard.
- **Next step that makes it stronger:** add a baseline scheduler and plot estimation MSE vs attack intensity.
