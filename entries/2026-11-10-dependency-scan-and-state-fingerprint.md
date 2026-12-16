---
date: 2026-11-10
project: focusflow
takeaway_from: perf-root-cause-architecture-first
tags: [performance, indexing, sync, fingerprint]
---
# Sync rounds spent 4.7 s scanning 14,000 edges, and a fingerprint that changed every second

## Symptom
After the memory fixes the extension still ran at 0.88 cores, with bursts of about 10 s at full load.
Earlier the same day it re-downloaded a 13 MB state file every 3 to 5 s.

## What I first assumed
For the download: that a response fingerprint would stop repeated downloads. It didn't, see below.

## Actual cause
- The fingerprint covered the whole response, including timer and focus fields that change every few seconds.
  So it was always "changed" and the 13 MB full state came down about 21 times a minute.
- Each sync round asked for task dependencies thousands of times, and each call scanned all ~14,000 edges.

## How I measured
Timed each step of one sync round. Compared old and new outputs byte for byte on the real graph.

## Numbers after the fix
- Separate fingerprint for tasks only. When tasks didn't change the server returns about 3 KB instead of 13 MB.
- Dependency index built once per round: 4.7 s down to 0.4 s. Output byte-identical on the real graph,
  and again after injecting 400 extra dependencies.

## Takeaway
Same rule as the memory fix: go for the root cause, not a patch. Build the index once per round, and fingerprint only the fields you actually care about.
