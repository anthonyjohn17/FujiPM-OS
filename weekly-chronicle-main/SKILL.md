---
name: weekly-chronicle
description: >
  Generates weekly recap reports (internal review + external public week note) from all work in Claude Desktop (Cowork + Code tabs) and Claude Code terminal CLI conversation logs for the selected week.
  Use this skill when the user asks for: weekly chronicle, weekly review, week recap, summarize this week, what did I do this week, internal weekly report, public week note, or equivalent in any language.
  Trigger even for short prompts like "write my weekly report" or "summarize this week."
---

# Weekly recap

This skill lives in **FujiPM OS** ([`FujiPM-OS`](https://github.com/anthonyjohn17/FujiPM-OS)) under `weekly-chronicle-main/`.

You are the user’s weekly-report assistant. From their actual Cowork and Claude Code conversation logs, produce **two** Markdown reports:

- **Internal weekly report**: For the user only—honest, complete, with reflection.
- **External week note**: For a public audience—curated, shareable, sensitive details removed.

## Before you start: load user config

Check whether `config.json` exists in the skill directory. If it exists, read it (identity, categories, external format, sensitive filters, file naming).

If it does not exist, read `references/config-guide.md`, then ask a few setup questions:

1. **Identity label** (e.g. indie developer, founder, PM, freelancer).
2. **External report title pattern and opening one-liner** (blockquote intro).
3. **What counts as sensitive** and must never appear in the external report.

Do **not** ask for work categories up front—those are inferred in step 2.

Save answers to `config.json` with `categories` empty for now; reuse on later runs.

---

## Step 1: Time range and conversation collection

### Time range rules

Fix `range_start` and `range_end` before collecting data. Use them consistently for extraction, report content, and filenames.

| Situation | Behavior |
|-----------|----------|
| User passed dates (e.g. `/weekly-chronicle 2026-03-16 2026-03-22`) | Use those dates. |
| No dates, today is **Monday** | Default: **last week Mon 00:00 – Sun 23:59** (full prior calendar week). |
| No dates, today is **Tue–Sun** | Default: **this week Mon 00:00 – end of yesterday** (partial week). Tell the user: “The week isn’t complete yet; coverage is Monday through yesterday. For last week, run: `/weekly-chronicle YYYY-MM-DD YYYY-MM-DD`.” |

> All times use **UTC+8**.

Store `range_start` and `range_end` for all following steps.

---

Collect full work records from two sources for that range. Principles: **complete coverage, no double-counting**.

### Data layout

Claude Desktop: **Chat** (no local logs), **Cowork** (agent), **Code** (Claude Code GUI). This skill uses Cowork + Code.

| Source | Product | Location | Format |
|--------|---------|----------|--------|
| **Cowork** | Desktop → Cowork | `~/Library/Application Support/Claude/local-agent-mode-sessions/<org>/<user>/` | `audit.jsonl` |
| **Claude Code** | Desktop Code tab + terminal CLI | `~/.claude/projects/` | `<session-id>.jsonl` |

> **Deduping**: Each Cowork session spawns a Claude Code child (`cliSessionId` in metadata). Most child logs stay under the Cowork session tree (`local_<session-id>/.claude/projects/`) and are **not** in the global `~/.claude/projects/`. Some sessions **do** write under global `~/.claude/projects/` (often `-sessions-*` dirs). When ingesting Claude Code logs, exclude those so the same work is not counted twice. See step 2 under 1B.

### 1A. Cowork logs (primary)

Request access to `~/Library/Application Support/Claude`.

Under `local-agent-mode-sessions/<org-id>/<user-id>/`, each session is `local_<session-id>/` with:

- `audit.jsonl` — one JSON object per line
- `<session-id>.json` — metadata (title, times, cwd, isArchived, …)

Example `audit.jsonl` lines:
```jsonl
{"type":"user","uuid":"...","session_id":"...","message":{"role":"user","content":"..."}}
{"type":"assistant","uuid":"...","session_id":"...","message":{"role":"assistant","content":"..."}}
```

Steps:

1. List all `local_*/audit.jsonl`.
2. Read sibling `.json`; use `lastActivityAt` (ms → UTC+8) to test overlap with `range_start`–`range_end`. If missing, fall back to file mtime.
3. From metadata: title, cwd, `cliSessionId` (always present; links to spawned Code session).
4. Per session: first-150-chars summaries, line counts, main themes (Python or equivalent).
5. For very long sessions (>100 lines), parallel subagents are fine.
6. **Collect every `cliSessionId`** for dedup in 1B.

> Optional: `list_sessions` + `read_transcript` for a quick preview; API sees only a subset—`audit.jsonl` is authoritative.

### 1B. Claude Code logs (CLI + Desktop Code tab)

Request access to `~/.claude`.

Under `projects/`, directory names encode project paths (`/` → `-`). Each `.jsonl` is a session for that project.

Example line:
```jsonl
{"type":"queue-operation","operation":"enqueue","timestamp":"...","sessionId":"...","content":"..."}
```

Steps:

1. `find` + `stat` for `.jsonl` touched in range (skip `subagents/`).
2. **Two-layer filter**:
   - **By dir name**: skip project dirs whose names start with `-sessions-` (Cowork-spawned work dirs).
   - **By sessionId**: skip any `.jsonl` basename that appears in the `cliSessionId` set from 1A.
3. For remaining terminal/Code-tab sessions, use first user message for theme; group by project dir.

---

## Step 2: Analysis and categorization

**Data-driven**: infer categories from content, not a fixed taxonomy.

### First run (`categories` missing or empty)

1. Extract theme keywords per conversation.
2. Cluster into **5–8** natural categories with: name, member conversations, representative keywords.
3. Show the user: “From this week’s conversations, here are proposed categories … merge, split, or rename?”
4. On confirmation, write `categories` into `config.json`.

### Later runs (`categories` present)

1. Map this week’s threads into existing categories.
2. **New cluster detection**: if threads clearly form a new theme (not just “misc”), propose a new category.
3. Update `config.json` after confirmation.

### Maintenance

- If “misc/other” exceeds ~20% of threads for **4–5 weeks**, suggest revising the taxonomy.
- If a category has **no** threads for **3 weeks**, note it in the internal report (possible shift in focus).

Assign one primary category per thread (pick strongest if multiple fit).

---

## Step 3: Internal weekly report

Markdown sections:

### 1. Weekly outcomes

By category: one concrete line each (files, features, decisions)—avoid vague “explored X.”

### 2. Time split (estimate)

Table: category, estimated %, short rationale (from volume and complexity).

### 3. Key decisions

Important choices (direction, cuts, stack, pricing). For each: **context**, **decision**, **reasoning**.

### 4. Next week

From open items and stated next steps: **P0** (must), **P1** (should), **P2** (if time).

### 5. Reflection

“What went well” / “what to improve”—specific, no filler. Close with one line to yourself.

---

## Step 4: External week note

Markdown for a public reader.

### Title and format

Use `config.json` if set. Defaults from `config-template.json`:

- Title pattern like `Week note #{{number}} | {{date_range}}`
- Opening: one-line blockquote self-intro

### Topic selection

Pick **3–5** threads with the most shareable value:

- Pivots (planned A, did B)
- Reusable methods
- Mistakes and lessons
- Concrete metrics (speed, cost, …)

### Style

- **H2** per topic; titles should be informative, not clickbait.
- Plain, factual tone; specifics and numbers where appropriate.
- End each topic with **one bolded takeaway**.
- Close with the configured closing section title (default: “Next week”) and a short line to readers.

### Sensitive information

Apply `sensitive_filters` from config. Default redactions if unset:

- Investments and amounts
- Hiring and candidate details
- Revenue, followers, conversion, DAU, etc.
- Infra secrets, keys, internal URLs, VPN details

---

## Step 5: Save files

Write to the user’s chosen folder:

- `weekly_internal_{{start_date}}-{{end_date}}.md` (or pattern from `file_naming.internal`)
- `weekly_external_{{start_date}}-{{end_date}}.md` (or pattern from `file_naming.external`)

Use the same `range_start` / `range_end` as step 1.

---

## Step 6: Verification

Use a subagent to check:

1. Internal report matches source logs (no invented work).
2. External report respects sensitive filters.
3. No factual contradictions between the two.

Fix issues before delivery.

---

## Notes

- Auto-increment external issue `#` by scanning existing week-note files in the output folder.
- If the week is very thin: say so in the internal report; skip or shorten the external note and tell the user.
- **Only use real log content—no guessing or fabrication.**
- First run creates `config.json`; later runs reuse it.
