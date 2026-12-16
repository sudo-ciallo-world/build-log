---
date: 2026-11-25
project: focusflow-browser-extension
takeaway_from: sg-web-capture-site-access
tags: [browser-extension, permissions, silent-failure]
---
# The browser extension stopped capturing for 6 days without a single error

## Symptom
My extension records chat conversations into a task graph. From Nov 19 it captured nothing, and nothing complained.

## What I first assumed
That the chat site had changed its page structure and my selectors broke.

## Actual cause
The browser had switched the extension's site access to "on click". The content scripts simply never ran.

## How I measured
Read the extension's permission state from the browser profile's preferences file before touching any selector.

## Numbers after the fix
Granting access again recaptured 59 messages right away. The extension now detects missing site permission and says so.

## Takeaway
Check permissions before selectors. And anything that can stop silently needs its own alert, so the user isn't the one who finds out six days later.
