---
date: 2026-12-11
project: agent-workflow
takeaway_from: light-delegation-claude-quota
tags: [llm-agents, delegation, measurement, cost]
---
# Delegating work to other coding agents cost as much as doing it myself

## Symptom
My main coding agent's weekly quota kept running out. I had been handing work to other agents to save it.

## What I first assumed
That writing a plan and handing it to a cheaper agent saves the expensive model's quota.

## Actual cause
The planner pays twice, once for the long plan and again for re-reviewing the result. The executor needs more rework rounds than in a direct chat.

## How I measured
Two months of local session logs, Oct 12 to Dec 11, token totals per task on the planner side, and how often I had to correct the result.
- Delegated task: 3.16M tokens on the planner side, about 3.9% of the weekly quota.
- The hardest quarter of tasks done directly: 3.14M, the same.
- My corrections afterwards: 70% vs 79%. Executor rework: 3.2 rounds vs 2.0 when I talked to it directly.

## Numbers after the fix
Switched to short specs and "show me the evidence" acceptance. The next week still: 6 delegated tasks at 5.6% quota each with 83% corrections,
vs 110 direct tasks at 1.4% with 34% corrections. Delegation is now limited to the hardest class of tasks, and a weekly script checks the numbers.

## Takeaway
Count the coordinator's cost too. If handing a task off costs about as much as doing it, do it yourself. Hand off only the hardest work, with a short brief, and judge the result once by its evidence.
