---
date: 2026-11-24
project: agy-codex-colors
takeaway_from: "-"
tags: [timeout, windows, status-line, agents, root-cause]
---
# Six fixes made the script faster. The timeout was in the other program

## Symptom
I run many sessions of the `agy` command-line agent side by side, each with a custom status line. When the PC got busy, several of them printed "Statusline error" at once. It came back for a month, with three different messages: `context deadline exceeded`, `exit status 1` and `TerminateProcess: Access is denied`.

## What I first assumed
That the status line script was too slow. Three different agents worked on it, and each one found something real:

| Date | Agent | What it changed | Why the error came back |
|---|---|---|---|
| Nov 24 | Claude | Added a small launcher that shows the last cached line after 0.7 s | The launcher itself has to start first. It reported that it could not find agy's own time limit |
| Nov 30 | Claude | Cut the wait to 0.2 s and added a timing log | The log starts when the launcher starts, so it could not see the delay before that. The limit was still unknown |
| Dec 7 | agy | Rewrote the script from Node to Go, 208 ms down to 34 ms. Also removed a bug from its own change the day before, which had started an extra process on every refresh | Starting `cmd.exe` and the program was still up to Windows |
| Dec 20 | Codex (Astra) | Capped the program's own work at 0.5 s | The cap covers only the time after the program has started. It said so in its report |
| Dec 24 | Claude | Gave the program high priority | The priority applies only once the program is running. It called this "reduced, not guaranteed" |
| Dec 26 | Codex (Astra) | Measured the startup delay for the first time and made starting cheaper, 940 ms down to 237 ms with 8 sessions at once | Tested with 8 parallel starts, not on a saturated CPU. There, starting alone took 2 to 5 s |

## Actual cause
agy gives the status line command 5 seconds, then kills it. The limit is a constant in its code and there is no setting for it. All three messages are that same kill, caught at different moments.

The script needed a few milliseconds. On a saturated CPU, Windows needed up to 5 seconds just to start it. No change inside the script could fix that.

Why it took seven rounds:

- **Nobody knew the limit.** Two reports said they could not find it, and the next rounds went on without it.
- **The measurements began too late.** The timing log started together with the program. In the December 26 test it showed 0 to 4 ms while the whole command took 538 to 736 ms.
- **No fix was tested on a saturated machine.** The error only appears there, so every version looked fine right after the change.
- **A failed check did not lead anywhere.** The automatic re-check after the December 20 fix found 9 more errors and even suspected that agy was killing the script. It ended with "still to be looked into", and nobody did. The next round started only when I pasted the error again.

## How I measured
Matched the error times with the CPU record: they fell into minutes with the CPU at 100%. Then disassembled the status line function in agy and read the constant, 5,000,000,000 ns. To confirm it, I gave two test sessions a status line that takes 8 seconds. The stock one failed with `exit status 1`. The one with a longer limit showed the line.

## Numbers after the fix
My wrapper around agy now raises the limit to about 60 seconds, in the memory of the running process only. The program file is not changed. If a new version looks different, nothing is patched.

- Between the December 26 fix and this one: 111 errors in 21 hours.
- In the first 11 minutes after it: 613 refreshes, no errors, with the CPU at 100% for 7 of those minutes.
- The slowest start in that window was 2.1 s, so a real start above 5 s has not been seen yet. A check of the logs is scheduled for December 29.

The CPU still gets saturated. This fix only stops the status line from failing because of it.

## Takeaway
Agent's summary: when something is killed for being slow, find out who kills it and after how long before making it faster. "I could not find the limit" was the open question, and it should have been the next task instead of a footnote.
