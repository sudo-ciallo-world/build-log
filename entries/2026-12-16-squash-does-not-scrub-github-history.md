---
date: 2026-12-16
project: repo-autopush
takeaway_from: repo-autopush
tags: [git, github, redaction, privacy]
---
# Squashing a repo's history did not make it safe to publish

## Symptom
I push about 30 of my own tools to private GitHub repos every night, after an automatic scrub of personal details. Before any repo goes public, a check scans its whole git history. Three repos still had private site names in old commits. The check counted 17, 22 and 427 hits.

## What I first assumed
The first rule we wrote down was this: while a repo is still private, squash its history into a single commit and force-push. Only repos that had already gone public would need to be deleted and recreated.

## Actual cause
A force-push doesn't remove the old commits from GitHub. Anyone who has a commit's hash can still open that commit. And the old hashes weren't secret anyway: the nightly timestamp manifest had recorded them. So squashing hid the history from the branch view but left it reachable.

## How I measured
The pre-publish check runs on every commit in a repo's history, not only on the current files. It runs a secret scan plus the personal-word and site-name lists, and writes the result to an audit file after every nightly push.

## Numbers after the fix
- 30 of 33 repos pass the history check.
- The 3 that fail stay private until they are deleted and re-uploaded with a fresh history. That step runs only with explicit consent.
- Private and adult-oriented material now goes to a separate, unlinked account and never reaches the main one.

## Takeaway
Private or adult-oriented projects belong on a separate account, never the one I use for job applications. Nothing goes public on its own: in the periodic review I pick which repos to publish, and the scrub keeps being checked after upload.
