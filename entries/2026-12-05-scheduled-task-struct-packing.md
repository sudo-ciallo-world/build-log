---
date: 2026-12-05
project: desktop
takeaway_from: trial-watch-auto-eval
tags: [windows, scheduled-task, ctypes, silent-failure]
---
# A daily maintenance task failed silently for 6 days because of struct packing

## Symptom
The compositor was back at 99% even though a scheduled job restarted it every morning.
The job's own log showed `OpenProcess ... err=5` every day since Nov 30.

## What I first assumed
That the job worked. I had run it by hand in an admin terminal and it succeeded.

## Actual cause
The Python `ctypes` structures for `LUID_AND_ATTRIBUTES` / `TOKEN_PRIVILEGES` were missing `_pack_ = 4`.
`c_int64` was aligned to 8 bytes, the struct layout shifted, and `AdjustTokenPrivileges` returned 1300.
Under the task's identity the process therefore had no debug privilege and could not open dwm.
My admin terminal didn't need that privilege, so the manual test hid the bug.

## How I measured
Read the job's log, then ran a probe task under the same identity as the real one instead of testing from my own shell.

## Numbers after the fix
6 days of silent failure. After adding `_pack_ = 4` the probe task under the real identity could open the process.

## Takeaway
Every scheduled job gets a check that it really ran, set up on the day the job is made. Nobody should have to ask whether it is still working.
