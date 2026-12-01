# Translated Muse Skills — Arabic + English

An index of Muse skills translated into Arabic and English for the Arab community. Each skill lives in its own standalone repository, translated, tested, and attributed to its original author.

Source: a list from [@shimis_88's post on X](https://x.com/shimis_88/status/2127324768064131091) (30 November 2026) about 7 Muse skills, plus one skill found while searching (ffmpeg-skill). One filter was applied to every candidate: **only what genuinely benefits Arab users**.

## Published skills

| Skill | What it does | Original author | Test result |
|---|---|---|---|
| [scrapling-ar-en](https://github.com/omerqazx1980/scrapling-ar-en) | Web page scraping (clean text and tables, even protected pages) | [D4Vinci](https://github.com/D4Vinci/Scrapling) — 107,298 stars | ✅ Works |
| [last30days-ar-en](https://github.com/omerqazx1980/last30days-ar-en) | Research any topic over the last 30 days across Reddit, X, YouTube and HN, with a sourced report | [Matt Van Horn](https://github.com/mvanhorn/last30days-skill) — 78,311 stars | ⚠️ Partial |
| [muse-grok-x-search-ar-en](https://github.com/omerqazx1980/muse-grok-x-search-ar-en) | Search X posts and replies via Grok (read-only) | [kgmkm](https://github.com/kgmkm/muse-grok-x-search) — 519 stars | ⚠️ Partial |
| [concat-ar-en](https://github.com/omerqazx1980/concat-ar-en) | Open-source video editor with an MCP server (cut, titles, captions, 4K export) | [jub0t](https://github.com/jub0t/Concat) — 23,700 stars | ✅ Works |
| [better-ui-ar-en](https://github.com/omerqazx1980/better-ui-ar-en) | Polish page interfaces with exact values (surfaces, icons, shadows) | [Jakub Krehel](https://github.com/jakubkrehel/skills) — 13,140 stars | ✅ Works |
| [better-motion-ar-en](https://github.com/omerqazx1980/better-motion-ar-en) | Interface motion with exact values (durations, easing, enter/exit, drag) | [Jakub Krehel](https://github.com/jakubkrehel/skills) — 13,140 stars | ✅ Works |
| [ffmpeg-skill-ar-en](https://github.com/omerqazx1980/ffmpeg-skill-ar-en) | Local video and audio editing with 41 FFmpeg tools (cut, 9:16, captions, loudness, delivery checks) | [kajisho5](https://github.com/kajisho5/ffmpeg-skill) — 13,085 stars | ✅ Works |

Star counts as of the test date: 1 December 2026.

## Test results in brief

- **Scrapling — works:** `scrapling 0.5.2` installed from PyPI; example.com and a Wikipedia table (242 rows) scraped, CLI command succeeded. Note: the `Fetcher` class needs the `[all]` extra (`pip install scrapling` alone is not enough).
- **last30days — partial:** the skill's procedure was run manually on a real topic and produced a compact sourced report matching the specified format; the skill engine itself was not executed, and the direct X, Reddit, TikTok and YouTube lanes were not tested.
- **muse-grok-x-search — partial:** structure and documented commands verified; a live query needs the user's own Grok subscription or xAI API key (not available in the test environment).
- **Concat — works:** official 0.2.13 AppImage (matching SHA-256); headless MCP handshake exposes 50 tools; a full edit-and-export flow (1280×720, H.264 + AAC, 4 seconds) succeeded.
- **better-ui — works:** 12 values matched on a test page (radii, shadows, icons).
- **better-motion — works:** 13 values matched on a test page (durations, easing, scales).
- **ffmpeg-skill — works:** file probe, 16:9 to 9:16 conversion, Arabic caption burn-in, −14.0 LUFS loudness, reels check (13 checks, 0 failures), silence removal.

## How to install a skill

1. Open the skill's repository from the table above.
2. Follow the install steps in its README (every repo has an Arabic README.md and an English README_EN.md).
3. A tutorial video showing the GitHub download step by step is coming — its script draft is in [`VIDEO_TUTORIAL_BRIEF.md`](VIDEO_TUTORIAL_BRIEF.md), and it is referenced in each skill's README (link to be added when published).

## Intro-video briefs

Each skill repository contains a `VIDEO_BRIEF.md` — a ready brief for a ~60-second intro video about the skill (what it does, why it benefits Arab users, the install step in brief).

## What was excluded, and why

| Skill | Reason for exclusion |
|---|---|
| muse-skills (jasonbitsmith) — 300 Chinese skills | Chinese services only (JD/12306/WeChat/Alipay), and no LICENSE file at all |
| nuwa-skill (alchaincyf) — distilling celebrities' thinking | Entertainment, no practical benefit |
| RoadtoASI/MUSE-skills | CC BY-NC 4.0 license forbids commercial use |
| Chinese/Vietnamese video skills (muse-video-prompt-skill, muse-video-skill, Muse-animated-short-film, stickman-video-director) | Prompt writing and animation, not matching the Shorts production method (motion graphics + voiceover) |
| claude-shorts, video-use, OpenMontage, Remotion/HyperFrames, manim-skill, vox-director, ghost-editor, claude-video-edit, talking-head | Overlap with the added skills, or paid keys, or platform requirements, or huge installs |
| LottieFiles/motion-design-skill | Design theory only, no executable component to test |
| The remaining 13 skills in jakubkrehel/skills | Interface design for developers, unrelated to the Arab user's work here |

## Important notice

- All skills are **third-party** — review them before installing, and never give any skill your credentials without understanding what it does with them.
- The translations are **unofficial community work**, not affiliated with or endorsed by the original authors. Each skill is attributed to its author with a link to the original repository and its license, at the top of its files and in its README.
- The English version in each repository is an English rendering written by us with the same instructions, commands and values; the original English stays in the author's repository.

## License

This index text itself is under the MIT License — see `LICENSE`. Each translated skill remains under its original author's license, as stated in its repository.
