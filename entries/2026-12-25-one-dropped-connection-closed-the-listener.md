---
date: 2026-12-25
project: python-accept-fix
takeaway_from: "-"
tags: [python, asyncio, windows, networking, watchdog]
---
# One dropped connection stopped a server that kept running

## Symptom
A small web page I open from my phone stopped loading. The server process was still alive and looked healthy from the outside.

## What I first assumed
Either the last repair had not worked, or the CPU was too busy to answer.

## Actual cause
Both guesses were partly right, because there were two failures.

- **The listener was gone.** On Windows, a client that resets its connection before it is accepted makes asyncio close the whole listening socket. The process lives on and refuses everyone. The log shows `Accept failed on a socket` with `WinError 64`. CPython tracks this as gh-93821.
- **The watchdog restarted a slow server.** Three timeouts in a row counted as dead. When the CPU was close to 100%, a working server was killed and stayed away for another one to four minutes.

## How I measured
Separated the log lines by type: `WinError 64` for the first failure, `timed out` for the second. Then matched the timeouts with the CPU record. All three fell into minutes close to full load.

## Numbers after the fix
The official change was copied into the five Python installs on the machine. The overlay service had lost its listener 17 times before that. The watchdog now restarts after two refused connections, but needs ten timeouts in a row. I have not yet counted failures over a longer period after the fix.

## Takeaway
Agent's summary: a refused connection and a slow answer need different reactions. A living process does not prove that the port is open.
