---
description: Start a new stint (work unit) — drops a marker in history and keeps you oriented
argument-hint: <stint name>
---

# /stint:start — open a work unit

The user is starting a named unit of work (a "stint"). Stint name: $ARGUMENTS

## Steps

1. **Check for an unclosed stint.** Scan the conversation history for the most recent `🏁 STINT START` marker. If one exists with no matching `🏁 STINT END` after it, tell the user the previous stint is still open and recommend running `/stint:end` first. Do not silently abandon it — ask whether to close it now or carry on. Nesting is not supported: one stint at a time.

2. **If no name was given** in $ARGUMENTS, ask the user for a short name (a few words).

3. **Drop the start marker.** Output exactly this line, on its own paragraph, so it is easy to locate later:

   🏁 STINT START: <name>

4. **Acknowledge scope.** In 1–2 lines, restate what this stint is about, based on the name and any context the user gave.

5. **Maintain the footer.** From now until the stint ends, end EVERY reply with a one-line status footer:

   📍 stint: <name> | <one-phrase current activity>

   This footer is the user's persistent reminder of which stint is active. Do not drop it as the session grows — it stays until `/stint:end`.

## Rules

- One stint at a time.
- Respond in the user's language; the markers (`🏁 STINT START:` / `🏁 STINT END:`) stay in English for searchability.
