---
date: 2026-12-02
project: browser-automation
takeaway_from: headless-brave-kills-main
tags: [browser, puppeteer, site-blocker, incident]
---
# One automation flag made a site blocker close every browser window

## Symptom
All browser windows closed at once, the main browser with all its tabs and the separate automation instance.

## What I first assumed
Not written down at the time.

## Actual cause
A browser had been launched with `--disable-extensions-except`. The installed site blocker (Cold Turkey)
treats that as tampering and ends every browser process of that brand 20 to 40 seconds later.
Puppeteer and Playwright add `--disable-extensions` by default, so any quick script that starts its own browser triggers it.

## How I measured
Reproduced it on purpose. With the flag, all browser processes were killed after about 21 s in one run
and 42 s in another. A control launch without the flag was still alive after 50 s.

## Numbers after the fix
A guard hook now blocks any agent command that launches a browser with that flag.
All automation attaches to the one existing debug browser instead of starting new ones.

## Takeaway
Never start your own copy of the user's main browser from automation. Test only inside the one dedicated debug browser.
