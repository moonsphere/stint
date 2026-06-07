# stint

Work-unit rituals for Claude Code. Mark where a piece of work starts, stay oriented while you drive, and get a guided pit stop (`/compact`) when it ends.

In F1, a *stint* is the run between pit stops. Same idea here: drive a stint → pit (compact with curated retention) → next stint → end of race (`/clear`).

## Why

Manual `/compact` at task boundaries is the right move — but nobody remembers to do it. And when auto-compact finally fires at 100% context, it is slow, expensive, and decides on its own what to keep. stint moves the ritual to where it belongs: the moment you finish a unit of work, with the model proposing exactly what's worth keeping based on what actually happened in that stint.

## Commands

The plugin is named `st` so the commands stay short to type.

| Command | What it does |
|---|---|
| `/st:start <name>` | Opens a stint: drops a `🏁 STINT START` marker into history and keeps a `📍 stint:` footer on every reply, so you always know what you're in |
| `/st:status` | Quick glance: which stint is active, what's happened so far |
| `/st:end` | Reviews everything since the start marker (done / decisions / dead ends / open items), lets you pick what to retain via a native multi-select, then hands you a ready-made `/compact 保留：...` command — or routes you to `/clear` if you're switching to unrelated work |

The model never runs `/compact` or `/clear` itself — it can't. It makes the decision informed and the command one keystroke away.

## Install

```
/plugin marketplace add moonsphere/stint
/plugin install st@stint
```

## How it works

No hooks, no scripts, no transcript parsing. The start marker is just a line in conversation history; at `/stint:end` the model reads its own context back to the marker and summarizes. Pure prompt-layer protocol — uninstalling removes everything.

## 中文简介

给 Claude Code 的工作单元仪式：`/st:start 工作名` 开工打标记，每轮回复尾部提醒你当前在哪个工作里；`/st:end` 收工时模型回扫这段历史，列出做了什么/关键决策/死胡同/未完事项，多选框选要保留的内容，生成现成的 `/compact 保留：...` 命令——或者切换无关工作时引导你 `/clear`。无 hook 无脚本，纯 prompt 协议。

## License

MIT
