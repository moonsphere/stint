---
description: Show the current stint and a quick recap of progress so far
---

# /stint:status — glance at the active stint

1. Find the most recent `🏁 STINT START: <name>` marker with no matching `🏁 STINT END` after it. If none, report that no stint is active and suggest `/stint:start <name>`.
2. Report: the stint name, when/how it started, a 3–5 bullet recap of what has happened since the marker, and any open items.
3. Keep it short — this is a glance, not a review. The full review happens at `/stint:end`.
