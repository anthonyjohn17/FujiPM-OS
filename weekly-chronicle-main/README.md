# Weekly Chronicle

Skill in [**FujiPM OS**](https://github.com/anthonyjohn17/FujiPM-OS) (`weekly-chronicle-main/`). A Claude skill that builds weekly recap reports from Claude Desktop (Cowork + Code tabs) and Claude Code CLI logs. It outputs:

- **Internal weekly report**: Full recap—outcomes, time split, decisions, next week, reflection.
- **External week note**: Curated for readers—with sensitive details filtered.

## Features

- **Broad capture**: Cowork sessions (including archived) and Claude Code (Desktop Code + terminal), with deduping of Cowork-spawned Code sessions.
- **Data-driven categories**: No fixed taxonomy at first; clusters from real threads, user confirms, then persisted; new clusters suggested over time.
- **Configurable redaction**: Keep finance, people, metrics, and security details out of the public note.
- **Verification pass**: Subagent cross-check for facts and leaks.

## Install

### Option A: From **FujiPM OS** (this monorepo)

Clone the repo and install the skill folder into Claude’s skills directory ([anthonyjohn17/FujiPM-OS](https://github.com/anthonyjohn17/FujiPM-OS)):

```bash
git clone https://github.com/anthonyjohn17/FujiPM-OS.git
cp -R FujiPM-OS/weekly-chronicle-main ~/.claude/skills/weekly-chronicle
# or: ln -s "$(pwd)/FujiPM-OS/weekly-chronicle-main" ~/.claude/skills/weekly-chronicle
```

### Option B: Skills CLI

With [Vercel Labs Skills CLI](https://github.com/vercel-labs/skills), if you publish this skill as its own package:

```bash
npx skills add <registry-org>/weekly-chronicle
```

### Option C: Standalone weekly-chronicle repo

If you maintain a separate repository for the skill only:

```bash
git clone https://github.com/anthonyjohn17/weekly-chronicle.git ~/.claude/skills/weekly-chronicle
```

## Usage

In Cowork or Claude Code, ask naturally, for example:

```
weekly chronicle
```

```
weekly review
```

```
summarize this week
```

```
what did I do this week
```

First run walks through a short config (identity, external format, sensitive rules). Categories are inferred from your logs afterward.

## Configuration

`config.json` is created on first run. Main fields:

| Field | Purpose |
|-------|---------|
| `identity` | Label and external opening line |
| `categories` | Work themes (auto-filled, then maintained) |
| `external_report` | Title template, topic count, style, audience |
| `sensitive_filters` | What to redact (with examples) |
| `file_naming` | Output filename templates |

See `references/config-guide.md`.

## Layout

```
weekly-chronicle/
├── SKILL.md
├── README.md
├── references/
│   └── config-guide.md
└── assets/
    └── config-template.json
```

## License

MIT — Copyright (c) 2026 [anthonyjohn17](https://github.com/anthonyjohn17)
