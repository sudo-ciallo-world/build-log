---
date: 2026-12-15
project: agent-workflow
takeaway_from: cachebeat-auto-global
tags: [llm, prompt-cache, cost, measurement]
---
# A prompt-cache keep-alive had a great hit rate and still lost money

## Symptom
I ran a small heartbeat that pinged idle agent sessions so their prompt cache stayed warm.

## What I first assumed
That a warm cache after long breaks saves more than the heartbeats cost.

## Actual cause
The hit rate was the wrong number. What matters is how often a session actually comes back after a long break and uses the warm cache.

## How I measured
- 224 heartbeats, 215 of them cache hits, at about $0.057 each, 70 to 100 heartbeats a day.
- In two weeks only 3 sessions came back after a long idle and benefited.

## Numbers after the fix
Removed. Expected value was negative.

## Takeaway
Give a new helper a fixed trial, count the times it actually helped, and delete it when the expected value is negative.
