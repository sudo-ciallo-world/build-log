---
date: 2026-11-29
project: desktop
takeaway_from: ditto-hang-screenpipe-uia
tags: [windows, ui-automation, etw, performance]
---
# A screen recorder froze other apps by walking their whole accessibility tree

## Symptom
The clipboard manager hung, and a file manager lagged at the same times.

## What I first assumed
Not written down at the time.

## Actual cause
A background screen-recording tool read every window through UI Automation with bulk fetches.
The clipboard manager's history list answered with about 6,600 rows, around 310,000 calls.

## How I measured
A UI Automation ETW trace showed which process made the calls and how many each target answered.
For the file manager: 984 + 476 calls in 15 s.

## Numbers after the fix
- A small UI Automation stub for the list: enumeration went from 3.9 s / 6,684 children to 8 ms / 3.
- Suspending the recorder dropped the file manager from 0.5 to 0.02 cores. The recorder stays off.

## Takeaway
If a background recorder freezes the apps you actually use, turn it off. Its benefit has to beat what it costs the foreground.
