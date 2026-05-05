---
name: content-vault-skill
description: Structured content workflow (e.g. Obsidian vault)—WeChat articles, short-note apps, video scripts, topic pipeline, revisions, and de-AI-editing. Covers vault search, drafting, review checklists, and platform specs.
---

# Content Vault skill

Part of **FujiPM OS** ([repo](https://github.com/anthonyjohn17/FujiPM-OS)) — folder `content-vault-skill/`.

> **Systematic beats ad hoc.**  
> Search your vault before drafting; reuse what already works. Every publish should add something durable.

## Routing

Load the right file from intent (ask if unclear):

| Need | Triggers | File |
|------|----------|------|
| Topics / no ideas | topic ideas, what to write | `../topic-pipeline-skill-main/SKILL-topic-core.md` |
| **Multi-platform (default)** | syndicate, one topic many cuts | `workflows/multi-platform.md` |
| WeChat / long article | article, essay, column | `SKILL-wechat.md` |
| Rednote-style notes | short notes, carousel, recommendations | `SKILL-rednote.md` |
| Video script | video, script, talking head | `SKILL-video.md` |
| Revise / de-AI | edit pass, less AI tone | `checklists/anti-ai-review.md` |
| Build library | save quotes, clips | Your vault’s content library folder |

## Non-negotiables

1. **No fake numbers** — cite or measure.  
2. **No stale “latest” claims** — search when tech moves fast.  
3. **No skipping vault search** — see `workflows/new-content.md` step 2.  
4. **No skipping user sign-off** — on topic, angle, and sponsor boundaries.  
5. **Honesty** — skip the piece rather than mislead.

Details: `principles/core-principles.md`.

## Default pipeline

```
Topic lock → vault search → draft → three-pass edit → publish → metrics → save patterns
```

Steps: `workflows/new-content.md`.

**Vault reminder**: Before drafting, check your structured library (concepts, lines, high-performing drafts, your notes, others’ notes, published archive)—process in `new-content.md` step 2.

## Deliverables

- Outline → draft → edited final.  
- Flag unverified claims or ask the user.  
- Run `checklists/anti-ai-review.md` before handoff.

## Index

| Need | Path |
|------|------|
| Principles | `principles/core-principles.md` |
| Multi-platform | `workflows/multi-platform.md` |
| Single-platform flow | `workflows/new-content.md` |
| Revisions | `workflows/revision.md` |
| Token tips | `workflows/token-optimization.md` |
| WeChat columns | `SKILL-wechat.md` → `platforms/wechat/*.md` |
| WeChat editorial voice | `SKILL-wechat-editorial.md` |
| Rednote | `SKILL-rednote.md` → `platforms/rednote/*.md` |
| Video | `SKILL-video.md` → `platforms/video/*.md` |
| X / Twitter | `platforms/twitter.md` |
| Microblog snippet | `platforms/microblog-snippet.md` |
| Distribution matrix | `templates/distribution-matrix.md` |
| Topic system | `../topic-pipeline-skill-main/SKILL-topic-core.md` |
| De-AI checklist | `checklists/anti-ai-review.md` |
| HKR-style check | `checklists/hkr-review.md` |

## Layout

```
content-vault-skill/
├── SKILL.md
├── SKILL-wechat.md
├── SKILL-wechat-editorial.md
├── SKILL-rednote.md
├── SKILL-video.md
├── workflows/
├── templates/
├── principles/
├── checklists/
└── platforms/
```
