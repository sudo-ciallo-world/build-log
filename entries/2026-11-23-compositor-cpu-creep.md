---
date: 2026-11-23
project: desktop
takeaway_from: dwm-creep-mouse-lag
tags: [windows, dwm, performance, window-events]
---
# Desktop compositor crept from 15% to over 100% of a core in one week

## Symptom
The mouse cursor started to drift and lag. `dwm.exe` used a full CPU core while the GPU sat at 3%.

## What I first assumed
Not written down at the time.

## Actual cause
A minimized game window kept moving itself, 60 to 125 window-location events per second.
dwm processes every one of them and its backlog grew day by day: about 15-20% of a core on Nov 16,
27%, then 60%, then over 100% by Nov 23.

## How I measured
Counted the window-move events per 5-second window and compared per-process CPU from two snapshots.

## Numbers after the fix
- Restarting dwm brought it to 7%.
- A small throttle that slows the game while it is minimized: 626 events per 5 s down to 62,
  game CPU 0.32 cores down to 0.02.

## Takeaway
Fix it without asking the user to change how they work. The game stays minimized, so the fix slows down the minimized window instead of closing it.
