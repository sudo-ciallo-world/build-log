---
date: 2026-12-11
project: dev-tooling
takeaway_from: -
tags: [windows, filesystem, junction, incident]
---
# A cleanup script followed a link and deleted 2,212 shared runtime files

## Symptom
A tool stopped working right after a disk cleanup / de-duplication script ran.

## What I first assumed
Not written down at the time.

## Actual cause
A `node_modules` folder was a link to a shared runtime directory. The custom directory walk treated it as a normal folder, went inside and deleted shared files.

## How I measured
Not written down at the time.

## Numbers after the fix
2,212 files restored. Every walk that moves or deletes files now checks `islink` / `isjunction` before descending.

## Takeaway
On Windows, links and junctions look like folders. Check for them before any recursive move or delete, or you end up deleting another program's real files.
