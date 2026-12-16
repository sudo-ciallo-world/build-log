---
date: 2026-11-09
project: focusflow-browser-extension
takeaway_from: perf-root-cause-architecture-first
tags: [browser-extension, memory, chrome-storage, cpu-profile]
---
# Extension crashes were a JS heap overflow caused by rewriting one big storage key

## Symptom
The extension crashed every now and then. The crash dump had exception code `0xe0000008`, V8 out of memory.
After the first fix it still used 92% CPU and 948 MB.

## What I first assumed
The coding agents first counted how often things were written and tried to write less often.
They kept "rewrite the whole graph on every change" as a given. Three fix rounds focused on storage writes
while the remaining cost was computation.

## Actual cause
Three layers:
1. One storage key held the full task state, 8.4 MB for 639 tasks, and 576 hidden tasks took 7.5 MB of it.
   It was rewritten about every 14 s. `chrome.storage.onChanged` hands the old and new value to every
   listener, and about 14 embedded side panels plus the background share one renderer process.
2. Any small graph change rewrote the whole graph, 5.8 MB compressed plus 8.9 MB uncompressed, every 7 to 60 s.
3. Every queued job deep-cloned the whole graph to read it, 40% of the background CPU.

## How I measured
- Read the storage engine's own LOG file for the size and interval of each table write, then mapped them to keys.
- A CPU profile of the background page in a separate debug browser.

## Numbers after the fix
- Whole-graph writes: from every 7 to 60 s to once in 4 minutes, the one migration write.
- A cleanup pass that was O(checks x nodes) went from 4.2 s to 0.17 s with an index, results checked item by item.
- After all rounds the extension process settled at about 0.39 cores.

## Takeaway
Put the root-cause redesign on the table first, even when it is the bigger change. What matters is low CPU and few bugs, not a small diff. Everyday writes touch only the current task; whole-graph work runs in its own batch.
