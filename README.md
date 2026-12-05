# Starter brain

Ready-made second brains for your AI. This is the free one: 42 short notes on the basics of sales, marketing, websites, brand and design, small-business finance and AI helpers, each one sourced and dated. Your AI reads them before it answers.

Works as a **Claude Code plugin** and as a plain **folder** your AI opens. It opens in **Obsidian** too, if you use it.

## Install as a Claude Code plugin
```
/plugin marketplace add loadabrain/starter-brain
/plugin install starter-brain@loadabrain
```
Then ask, for example: *"Using the starter brain, how should I price a service project? Show the sources."*

## Use as a folder
1. Download or clone this repo.
2. Open your AI in this folder: Claude Code, or Codex in the ChatGPT desktop app.
3. Ask it: `Read START HERE.md, then answer my questions from these notes.`
4. Optional: open the folder in Obsidian ("Open folder as vault") to read the notes yourself. Your AI doesn't need it.

Built and tested with Claude Code. The same rules are in `CLAUDE.md` (Claude) and `AGENTS.md` (Codex). New to using AI on your computer? See `START HERE.md`.

## What's inside
- `starter-brain/`: the Claude Code plugin, and nothing else.
- `starter-brain/skills/starter-brain/notes/`: 42 notes in 6 fields. Each has a summary, dated sources and a `confidence` value.
- `starter-brain/skills/starter-brain/SKILL.md`: the rules your AI follows and a list of every note.
- At the root: `START HERE.md`, the rules files (`CLAUDE.md`, `AGENTS.md`) and `my-notes/`, for using the repo as a folder or an Obsidian vault.
- No scripts, hooks, MCP servers or network calls. Nothing runs on install.

## Good to know
- Not legal or financial advice. Notes on rules quote their sources and dates; check the current rules before you act.
- Your own notes go in `my-notes/`.
- Licence: free to use, not for resale (see `LICENSE.md`). Sources keep their own rights.

Made by Load a Brain. Full brains: [loadabrain.com](https://loadabrain.com/?ref=github)
