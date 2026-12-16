# build-log

A running log of real problems I hit while building my own tools: a personal work system
(task graph, browser extension, desktop overlay) plus the agent tooling around it.

Each entry is one problem. The point is the reasoning trail, not the fix alone:

| Section | What goes there |
|---|---|
| Symptom | What I actually saw, with numbers if I had them |
| What I first assumed | The first explanation, including wrong ones. "Not written down at the time" if I don't know |
| Actual cause | What it really was |
| How I measured | The tool or test that settled it |
| Numbers after the fix | Before/after, measured the same way |
| Takeaway | One line I'd tell someone else |

File name: `entries/YYYY-MM-DD-<slug>.md`. The date is when the problem was found.

Frontmatter: `date`, `project`, `tags`, and `reviewed`. `reviewed: false` means the entry was
drafted from my notes and I haven't re-read it yet.

Most of the code behind these entries was written together with coding agents. Where an agent's
first idea was wrong, the entry says so, because steering them is half of the work.
