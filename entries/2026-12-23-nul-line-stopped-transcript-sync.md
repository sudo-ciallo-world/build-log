---
date: 2026-12-23
project: focusflow-core
takeaway_from: sg-sync-breakpoints-1223
tags: [sync, transcripts, silent-failure, sqlite]
---
# One garbage line after a power cut stopped session sync for nine days

## Symptom
The desktop overlay kept pointing at the same task for days, although I had already moved on inside the agent session. Cards for finished work stayed open.

## What I first assumed
That the work had been picked up and the cards were only waiting for my acceptance, or that parsing had failed. I did not know which.

## Actual cause
Two separate failures. A forced power-off had left a line of NUL bytes in a session transcript. The reader rejected the whole file and reported nothing, so new messages stopped arriving.

The second one was in the update step. When two cards read the same session, the model tried to create a card with an id that already existed. The whole batch was rejected with a conflict, retried every minute or two, and blocked the work behind it.

## How I measured
Compared the message count in the original transcript with the count in the database. After the missing messages were back and the cards still did not change, the core service log showed a write conflict on every run.

## Numbers after the fix
22 messages had been missed in the main session since December 14. The conflicting update had run 387 times for nothing. After the fix both affected sessions were read up to their last message.

## Takeaway
I had settled these things in the agent session, so the graph has to show it. It should only show what I have not accepted and not closed, with the same count everywhere.
