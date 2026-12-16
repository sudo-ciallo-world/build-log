---
date: 2026-11-24
project: dev-tooling
takeaway_from: codex-statusline-git-popup
tags: [windows, sandbox, statusline, git]
---
# Random git.exe crash popups came from a status bar running inside a sandbox

## Symptom
`git.exe - Application Error 0xc0000142` dialogs popped up at random.

## What I first assumed
That a background sync job's git calls were failing.

## Actual cause
The coding agent's status bar had git-branch items. It ran `git` inside the sandbox account, racing the sandbox's own setup refresh, and git crashed on start.

## How I measured
Checked the sandbox log for git process starts before and after the change.

## Numbers after the fix
Removed the git items from the config and from a second copy kept by a config manager. The sandbox log showed 0 git calls afterwards.

## Takeaway
Something that runs all day must never show a window or an error popup. A popup from a status bar looks like a real failure and costs attention every time.
