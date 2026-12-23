---
date: 2026-12-22
project: focusflow
takeaway_from: focus-loop-wait-ai
tags: [reminders, fallback, code-paths, testing]
---
# A reminder popped up 15 times in one day with nothing in it

## Symptom
On December 18 the "you are stuck, do this next" popup fired 15 times. The line that should name the next step was empty every time.

## What I first assumed
That this was already fixed. The same blank popup had shown up two days earlier and had been patched on December 17.

## Actual cause
The first patch covered two places that produce the next step. Others still returned an empty title when the task had no small steps, including the one used when the daily goal is "finish the whole task". That was the goal on December 18.

## How I measured
Read the logged reminder events for each day and traced which function had supplied the empty text.

## Numbers after the fix
0 blank popups out of 30 between December 20 and 22. Six of those 30 fell back to the task title. None of the six was followed by progress within 20 minutes, so a title removes the blank but does not help me start.

## Takeaway
If the main task has no small steps, just remind me with the title of the main task.
