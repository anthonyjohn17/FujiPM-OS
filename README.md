# FujiPM OS

A portfolio monorepo: one **TypeScript multi-agent runtime** plus three **Claude Agent Skills** (markdown playbooks with YAML front matter). Together they cover **orchestrated AI execution**, **weekly work intelligence**, **topic and editorial planning**, and **multi-platform content production**.

**Maintainer:** [anthonyjohn17](https://github.com/anthonyjohn17) · **Suggested GitHub repo name:** `FujiPM-OS` (display name *FujiPM OS*).

```bash
git clone https://github.com/anthonyjohn17/FujiPM-OS.git
cd FujiPM-OS
```

For the runnable TypeScript library, use `cd open-multi-agent-main` then `npm install && npm run build && npm test` (requires Node.js ≥ 18).

**Claude skills:** copy or symlink each skill folder into `~/.claude/skills/<skill-name>/` — for example `weekly-chronicle-main` → `~/.claude/skills/weekly-chronicle`, `topic-pipeline-skill-main` → `~/.claude/skills/topic-pipeline`, `content-vault-skill` → `~/.claude/skills/content-vault` (names can match your preference; see each skill’s `SKILL.md`).

| Folder | Kind | One-line role |
|--------|------|----------------|
| [`open-multi-agent-main/`](./open-multi-agent-main/) | npm library (TypeScript) | Run teams of LLM agents with tools, DAG tasks, tracing, and structured outputs |
| [`weekly-chronicle-main/`](./weekly-chronicle-main/) | Skill | Turn Claude Desktop + Claude Code logs into internal + external weekly reports |
| [`topic-pipeline-skill-main/`](./topic-pipeline-skill-main/) | Skill | Industrial topic pipeline: eight sources, weekly meeting, angle lock, metrics loop |
| [`content-vault-skill/`](./content-vault-skill/) | Skill | Vault-aware drafting, platform specs (WeChat, Rednote, video, X), revisions, de-AI editing |

Root [`LICENSE`](./LICENSE) is MIT ([anthonyjohn17](https://github.com/anthonyjohn17)).

---

## `open-multi-agent-main` — Open Multi-Agent

**What it is:** A small, auditable **Node.js / TypeScript framework** for multi-agent workflows. You get `runAgent()`, `runTeam()`, and `runTasks()` from a single orchestrator; teams share a message bus and optional shared memory.

**What it does on its own**

- **Goal → plan → execute:** `runTeam(team, goal)` uses a coordinator model to decompose the goal into a task graph (dependencies + assignees), runs independent tasks in parallel, and synthesizes a final answer.
- **Explicit pipelines:** `runTasks()` when you already know the DAG (e.g. design → implement → test + review).
- **Single agent:** `runAgent()` for one-shot or streaming runs.
- **Models:** Anthropic (Claude), OpenAI (GPT), GitHub Copilot, and OpenAI-compatible endpoints (Ollama, vLLM, LM Studio, etc.); mixed models in one team.
- **Tools:** Built-ins — `bash`, `file_read`, `file_write`, `file_edit`, `grep` — plus `defineTool()` with Zod schemas.
- **Reliability & ops:** Optional `outputSchema` (Zod) with parse + one retry; task-level `maxRetries` with backoff; `onTrace` for spans (LLM, tools, tasks, agents) and `onProgress` for live status.
- **Patterns:** Fan-out / aggregate (`runParallel()`), structured JSON results, token usage aggregation for billing.

**Typical uses without the skills**

- Internal automation: codegen, refactors, repo-wide search/edit, CI-adjacent agents.
- Prototypes for “agent products” (APIs, CLIs, serverless functions) where you need **code you own** rather than only chat UX.
- Evaluation harnesses: same team config, swap `baseURL` / model per agent.

**How to run it**

- Node.js ≥ 18; `npm install` in `open-multi-agent-main`, then `npm run build`, `npm test`.
- Examples: `npx tsx examples/01-single-agent.ts` through `11-trace-observability.ts` (see package README).

**Deep reference:** [`open-multi-agent-main/README.md`](./open-multi-agent-main/README.md), [`open-multi-agent-main/CLAUDE.md`](./open-multi-agent-main/CLAUDE.md).

---

## `weekly-chronicle-main` — Weekly Chronicle (skill)

**What it is:** A **Claude skill** that instructs the model to build **two Markdown reports** from *real* local logs: an **internal** weekly recap (full detail + reflection) and an **external** “week note” (shareable, redacted).

**What it does on its own**

- **Ingestion:** Reads Claude **Cowork** sessions (`audit.jsonl` under macOS Claude app support) and **Claude Code** sessions (`~/.claude/projects/*.jsonl`), with **deduping** rules so Cowork-spawned Code work is not double-counted.
- **Time ranges:** Supports explicit date args; otherwise defaults to last full week (Mon–Sun) or partial week with clear messaging (UTC+8 in the skill spec).
- **Taxonomy:** **Data-driven categories** — first run clusters themes from conversations; user confirms; later runs map to categories and can propose new clusters.
- **Outputs:** Structured sections (outcomes, time split, decisions, next week, reflection) plus a curated external note with **configurable sensitive filters** (finance, people, metrics, secrets, etc.).
- **Quality gate:** Verification pass (subagent) for factual alignment and leak checks before handoff.
- **Config:** `config.json` on first run (identity, external format, filters, file naming); see `references/config-guide.md`.

**Typical uses without the other skills**

- Personal or lead **operating rhythm**: honest retrospective + safe public narrative.
- **Evidence-based** “what did we ship / decide” without manual timesheets.

**Install:** Vercel Labs Skills CLI (`npx skills add …`) or clone into `~/.claude/skills/weekly-chronicle` (see skill README).

**Deep reference:** [`weekly-chronicle-main/README.md`](./weekly-chronicle-main/README.md), [`weekly-chronicle-main/SKILL.md`](./weekly-chronicle-main/SKILL.md).

---

## `topic-pipeline-skill-main` — Topic Pipeline (skill)

**What it is:** A **Claude skill** that loads a large core playbook (`SKILL-topic-core.md`) for **editorial / creator topic operations**: where ideas come from, how to rank them, how to lock an angle, and how metrics close the loop.

**What it does on its own**

- **Eight topic sources:** Industry news and trends; reference creators; high-performing smaller accounts; personal sparks; audience signals; sponsored lane; own product line; repurposing / follow-ups — each with cadence and output type guidance.
- **Weekly topic meeting (~30 min):** Candidate table → filter (material, audience, angle) → rank → commit to 2–3 topics → **lock one-sentence angle** per topic.
- **Breaking-news fast path:** Severity S–C with time windows and guardrails (e.g. one active breaking thread).
- **Production philosophy:** **Video script as master** by default; long article / short notes / posts as adaptations; explicit exceptions for data-heavy or non-visual topics.
- **Metrics:** One row per published piece; monthly review to adjust source mix.
- **Topic pool hygiene:** Backlog size, staleness, evergreen share.

**Non-negotiables (in skill):** No default platform lock-in; verify “latest” with web search; **user confirmation before drafting**; log metrics per publish.

**Typical uses without Content Vault**

- Standalone **editorial calendar** and **angle discipline** for any channel mix.
- **Team ritual** doc: how PMM or founders pick narratives for the week.

**Deep reference:** [`topic-pipeline-skill-main/SKILL.md`](./topic-pipeline-skill-main/SKILL.md), [`topic-pipeline-skill-main/SKILL-topic-core.md`](./topic-pipeline-skill-main/SKILL-topic-core.md).

---

## `content-vault-skill` — Content Vault (skill)

**What it is:** A **Claude skill** for **structured content workflows** (designed around an Obsidian-style vault): search-before-write, multi-platform syndication, platform-specific specs, revision passes, and **de-AI** editing checklists.

**What it does on its own**

- **Routing:** `SKILL.md` maps user intent to files — WeChat longform (`SKILL-wechat.md`), Rednote-style (`SKILL-rednote.md`), video (`SKILL-video.md`), multi-platform (`workflows/multi-platform.md`), revisions, token tips, etc.
- **Default pipeline:** Topic lock → vault search → draft → three-pass edit → publish → metrics → save patterns (`workflows/new-content.md`).
- **Principles:** No fake numbers; no stale “latest” without search; vault search mandatory; user sign-off on topic, angle, sponsor boundaries; honesty over shipping misleading copy (`principles/core-principles.md`).
- **Deliverables:** Outline → draft → edited final; `checklists/anti-ai-review.md` (and HKR-style check) before handoff.
- **Platform packs:** WeChat (multiple content types under `platforms/wechat/`), Rednote, video, Twitter/X, microblog snippets; templates include distribution matrix and editorial WeChat templates.

**Typical uses without Topic Pipeline**

- You already know the topic; you want **consistent format** and **quality bars** per channel.

**Deep reference:** [`content-vault-skill/SKILL.md`](./content-vault-skill/SKILL.md) and the index table inside it.

---

## Using everything together

The skills already encode one intended chain:

```text
topic-pipeline-skill (confirmed topic + core angle)
  → content-vault-skill: SKILL-video.md + workflows/multi-platform.md
  → metrics row → next topic cycle
```

**Conceptual layering**

1. **Open Multi-Agent** = runtime for *building products* that call models and tools (servers, scripts, internal tools). It does not read Claude Desktop logs; it executes *your* graph in Node.
2. **Weekly Chronicle** = *retrospective intelligence* on *how you actually used* Claude (Cowork + Code). It improves personal and team narrative fidelity.
3. **Topic Pipeline + Content Vault** = *forward-looking editorial factory* from ideation through multi-platform assets, with explicit ethics and verification habits.

**Composition ideas**

- **Human-in-the-loop product:** Use Open Multi-Agent to implement APIs or batch jobs; use Topic Pipeline + Content Vault skills inside Claude to produce launch narratives, changelog posts, and support macros — Weekly Chronicle summarizes the week of both human and agent work.
- **Same principles, two surfaces:** The skills emphasize angle lock, no invented facts, and metrics; Open Multi-Agent can enforce **structured outputs** (`outputSchema`) and **traces** for the same rigor in custom software.
- **PM workflow:** Weekly Chronicle → extract “decisions” and “next week” → feed as inputs to next week’s topic meeting (skill-assisted) → ship external week note + product comms via Content Vault workflows.

For creative and strategic scenarios (especially for PM / AI architect roles), see [`Ideas.md`](./Ideas.md).

---

## Publish to GitHub

1. On GitHub, create a repository named **`FujiPM-OS`** (empty: no README, no license wizard if you already have them here).
2. From this folder (this tree already has a `main` branch with commits):
   ```bash
   git remote add origin https://github.com/anthonyjohn17/FujiPM-OS.git
   git push -u origin main
   ```
   If your local repo is still empty instead, run `git add .` and `git commit -m "Initial commit: FujiPM OS"` before `git push`.
3. Enable **GitHub Actions** if prompted; workflows in `.github/workflows/` run `lint` + `tests` on `open-multi-agent-main` for Node 18 / 20 / 22.

Set the repo **About** description to something like: *FujiPM OS — multi-agent TypeScript runtime + Claude skills for editorial and weekly workflows.*
