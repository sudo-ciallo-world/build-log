---
date: 2026-12-24
project: focusflow
takeaway_from: focus-loop-wait-ai
tags: [task-switching, state, source-of-truth, reminders]
---
# Finishing one small step moved me to a different main task

## Symptom
I ticked off a single small step and the desktop overlay switched its main task to another project. What I was working on and what the system thought I was working on no longer matched.

## What I first assumed
Not written down at the time.

## Actual cause
A rule added the day before said that any one finished step completes a daily minimum goal. The code that picks the main task took "goal completed" as "move on to the next goal", so it switched at once.

Three other things made it worse. The overlay and the reminder gate each calculated the main task separately. The list for switching back by hand had no candidates left. Steps were also cut down to the range of the goal, so a manual switch jumped back at the next pause.

## How I measured
Traced which code wrote the main task after a step was completed, then compared what the overlay and the gate returned for the same state.

## Numbers after the fix
Two calculations of the main task became one, and one function now handles every manual change. Tests cover the switch. I have no before/after count of unwanted switches, because they were not logged as such.

## Takeaway
Only I change the main task. A finished minimum goal may offer the next one, but it must not switch by itself.
