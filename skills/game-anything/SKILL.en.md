---
name: game-anything
description: "Turn any lesson into an interactive browser learning game with a coding agent, using HKUDS/Game-Anything (MIT)."
---

> Summary of the upstream project, not a full copy of its handbook. Source: <https://github.com/HKUDS/Game-Anything> by HKUDS and contributors, MIT license (see `LICENSE`). Pulled 2026-12-15 at commit `9ac7908`, version 0.1.3. The upstream README is authoritative.

# Game-Anything — summary

Game-Anything turns a learning goal into a playable browser game whose rules encode the subject's real rules, with immediate feedback and replay, instead of passive quizzes. It ships a `ga` CLI, a skills handbook for coding agents (start with `ga-start`), genre/style kits, six verification checks (`ga verify`), and GameHub, a catalogue of 21 ready browser games across 10 fields (as of 2026-12-15; ready games are in English and Simplified Chinese).

## Install

Requires Node.js 20.10+ and npm. In a new empty folder:

```bash
npx --yes game-anything@latest init
```

Then open the folder in your coding assistant and say "Use `ga-start` to make a game about …". Check the install with `npx --no-install ga doctor --require-browser`. Setup downloads Chromium, an isolated Python environment, audio tools and FFmpeg.

From source: `git clone https://github.com/HKUDS/Game-Anything.git`, `npm install`, then `bash scripts/install.sh <workspace>`.

## Supported coding agents

One install works in Codex, Claude Code, WorkBuddy, Gemini CLI, Antigravity CLI, Cursor, OpenCode, DeepSeek Harness, GitHub Copilot and nanobot. Automated independent review is available in a subset. On Windows use Git Bash or WSL.

## Modes and core commands

Native mode lets the agent design everything; Guided mode checkpoints mechanics, art direction and the first scene with you. Core commands: `ga init <dir>`, `ga serve <dir>`, `ga verify <dir>` (six checks), `ga export`, `ga pack`, `ga publish`.

## Caveats

Created 2026-12-06, version 0.1.3: very new and fast-moving. Verify the subject rules it builds against your own source before teaching with a generated game.
