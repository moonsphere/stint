---
description: Close the current stint — review what was done, choose what to keep, get a ready-made /compact command
---

# /st:end — close the work unit

The user is closing the current stint.

## Steps

1. **Locate the stint.** Find the most recent `🏁 STINT START: <name>` marker in the conversation history. Everything between that marker and now is the stint's record. If no marker exists, say so and offer a generic review of recent work instead.

2. **Review the stint.** From the stint's portion of history, compile a short structured list (not prose):
   - **Done** — what was accomplished: files changed, commands run, artifacts produced
   - **Decisions** — choices made and the reasons (usually the most valuable thing to keep)
   - **Dead ends** — approaches tried and failed, with the exact error if any (prevents re-trying them later)
   - **Open items** — anything unfinished or deferred

3. **Offer retention choices.** Use the AskUserQuestion tool with two questions:
   - *"compact 时保留哪些？"* (multiSelect: true) — options drawn from the review above: decisions, dead ends, open items, file list. Group small related items so there are at most 4 options.
   - *"接下来？"* (single select) — options: "compact 后继续下个工作" / "不 compact 直接继续" / "工作全换，准备 /clear"

4. **Emit the closing marker** on its own paragraph:

   🏁 STINT END: <name>

5. **Act on the choice:**
   - **Compact path** → three moves, in order:

     1. **Plant the directive in history.** End your reply with a clearly addressed block — the compaction summarizer reads the whole conversation and this message is the most recent thing it sees:

        > ⚠️ **COMPACTION DIRECTIVE** — when this conversation is compacted, preserve: <user-selected items, verbatim where it matters>

     2. **Try the clipboard.** Via Bash, copy the full explicit command `/compact 保留：<items>` to the clipboard using whichever tool exists (`wl-copy`, `xclip -selection clipboard`, `xsel -ib`, `pbcopy`). Claude's shell often lacks `WAYLAND_DISPLAY`/`DISPLAY`; if `wl-copy` fails to connect and a socket exists at `/run/user/$(id -u)/wayland-0`, retry as `WAYLAND_DISPLAY=wayland-0 XDG_RUNTIME_DIR=/run/user/$(id -u) wl-copy`. If no tool is installed, skip silently — do not error, do not suggest installing anything.

     3. **Tell the user the cheap path:** just type `/compact` with no arguments — the directive block steers retention from inside the history. If the clipboard copy succeeded, also mention the full command is ready to paste for an explicit-args run.
   - **No compact** → confirm the stint is closed and stop the footer.
   - **Clear path** → suggest the user run `/clear`. Remind them anything worth keeping across a clear must be written to a file first, and offer to write a summary file before they clear.

## Rules

- Never attempt to run `/compact` or `/clear` yourself — only the user can. Your job is to make the choice informed and the command one keystroke away.
- Stop emitting the `📍 stint:` footer once the stint is closed.
- Respond in the user's language; markers stay in English.
