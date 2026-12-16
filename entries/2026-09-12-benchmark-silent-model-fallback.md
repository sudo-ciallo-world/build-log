---
date: 2026-09-12
project: agent-bench
takeaway_from: bench-run-purity
tags: [llm-agents, benchmark, data-quality]
---
# A benchmark "winner" was secretly running a different model

## Symptom
Comparing three agent harnesses on the same model: one passed 3/3 tasks while the other two failed 0/3.

## What I first assumed
That the winning harness was simply better.

## Actual cause
- The requested model had a short outage at the API relay. Two harnesses returned empty sessions.
  The third has a retry fallback that silently switches models: only its first turn used the requested model, the next 10 to 26 turns used another one.
- Harness side calls don't appear in session logs at all. The relay's usage table showed 47 extra advisor calls to another model.
- Another upstream answered 124 of 510 requests (about 24%) with HTTP 200, 0 tokens and a "not enough credits" text, which the model then read as a real answer.

## How I measured
Every run gets a purity check: which models appear (`pure`), and whether it did anything at all (`dead`).
Cross-checked with the relay's per-request usage log by user agent and time window.

## Numbers after the fix
Clean rerun: 11 tasks x 3 harnesses x 3 repeats = 99 runs, 99/99 passed, 0 impure, 0 dead. Quality was tied,
so the real difference was cost: one harness pushed 2.2x the context of another for the same tasks.

## Takeaway
Check every run's real model and output size before comparing anything. A batch where one tool quietly switched models is worse than no data, so drop it and rerun.
