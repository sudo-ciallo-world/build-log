---
date: 2026-11-25
project: background-services
reviewed: false
tags: [windows, subprocess, creationflags]
---
# DETACHED_PROCESS silently cancels CREATE_NO_WINDOW

## Symptom
After a reboot, 3 Python and 2 cmd console windows popped up from background services that were supposed to be invisible.

## What I first assumed
Not written down at the time.

## Actual cause
The launcher used `CREATE_NO_WINDOW | DETACHED_PROCESS`. With `DETACHED_PROCESS` the child has no console at all,
so `CREATE_NO_WINDOW` is ignored. Every console program the child starts next opens its own visible window.
A venv `python.exe` is itself a launcher that starts another `python.exe`, so even "one" Python process is two levels deep.

## How I measured
Walked the full parent/child process chain of each window instead of only the first process.

## Numbers after the fix
Switched to `CREATE_NO_WINDOW | CREATE_NEW_PROCESS_GROUP`, so grandchildren inherit the hidden console.
Since then every background job has to pass a check that triggers it and watches 30 s for any new window before it ships.

## Takeaway
Hide the console at creation and check the whole process tree. Hiding windows after they appear doesn't count.
