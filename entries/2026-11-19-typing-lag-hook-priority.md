---
date: 2026-11-19
project: desktop
takeaway_from: input-hook-priority
tags: [windows, input, keyboard-hooks, priority]
---
# Typing lagged because keyboard hook processes ran at low priority

## Symptom
Typing and mouse movement stuttered whenever the CPU was busy.

## What I first assumed
That full CPU load alone caused it.

## Actual cause
Several AutoHotkey scripts with global keyboard hooks were started by scheduled tasks at BelowNormal priority.
Windows passes each input event through every low-level hook in turn, so a hook process that can't get CPU time delays every keystroke.

## How I measured
- Loaded all 8 cores for 45 s at BelowNormal and at Normal: 0 mouse stalls, so plain load wasn't it.
- Raising 64 hook threads to priority 15 didn't help either, so I looked at which processes owned hooks and at their priority.

## Numbers after the fix
A priority guard keeps hook processes and input methods at High. Keyboard lag under load went away.
The mouse part was not fully explained; a separate whole-desktop freeze was traced to a burst of short-lived processes.

## Takeaway
Typing and the mouse have to stay smooth even when the CPU is full. Background work may be slow; input may not.
