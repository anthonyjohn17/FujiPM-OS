# Topic backlog management

> Capture, classify, and review ideas so nothing useful disappears.

---

## Why a backlog?

```
Problems:
- Blank page when you have time
- No time when you have ideas
- Good sparks forgotten

Fix:
A single pool you review on a schedule
```

---

## Where it lives (example layout)

```
01 topic pipeline/
├── topic-pool.md           # quick captures
├── inspiration-inbox.md    # daily sparks
├── in-progress/            # committed, not shipped
├── research/               # benchmarks and scans
└── audience-insights/      # questions and patterns
```

Adjust folder names to your vault.

---

## Suggested fields

| Field | Type | Purpose |
|-------|------|---------|
| Title | text | Working headline |
| Status | enum | spark / research / ready / writing / shipped / dropped |
| Platforms | multi | article / notes / video |
| Column | enum | depth / news / tutorial / review / opinion … |
| Urgency | enum | 24h / week / evergreen |
| Effort | scale | 1–5 stars |
| Assets % | 0–100 | How ready materials are |
| Priority score | number | Optional, from topic-priority.md |
| Source | text | Where the idea came from |
| Links | urls | References |
| Notes | text | Angle, open questions |
| Created | date | |
| Due | date | If time-bound |

---

## Status flow

```
spark → research → ready → writing → shipped
                    ↓
                 dropped (with reason)
```

| Status | Meaning | Next step |
|--------|---------|-----------|
| Spark | Raw idea | Review in weekly pass |
| Research | Needs reading / tests | Gather sources |
| Ready | Can draft | Enter creation workflow |
| Writing | In progress | Track milestones |
| Shipped | Published | Log metrics |
| Dropped | Will not do | Note why |

---

## Habits

### Capture often

```
Interesting moment → log
Half-formed angle → log
Reader question → log
Strong competitor post → log
```

### Quick capture template

```
Title: one line
Source:
Angle:
Urgency / effort (gut check):
```

### Tools

Obsidian, Notion, spreadsheet, or inbox → weekly file merge.

---

## Review cadence

### Weekly (~15 min)

- [ ] New sparks—promote or drop  
- [ ] Research items—advance or park  
- [ ] Ready items—schedule  
- [ ] Stale urgent items—ship or downgrade  

### Monthly (~30 min)

- [ ] Remove expired news ideas  
- [ ] Archive dropped with reasons  
- [ ] Check which topic types shipped fastest  
- [ ] Fill gaps (e.g. more evergreen)  

### Quarterly (~1 h)

- [ ] Output mix vs. goals  
- [ ] Patterns in high-performing topics  
- [ ] Adjust pillars  
- [ ] Refresh benchmark account list  

---

## Classification

### By urgency

| Bucket | Meaning | Handling |
|--------|---------|----------|
| Hot | ~24–48h | Decide immediately |
| Normal | ~1 week | Near-term queue |
| Evergreen | None | Reserve for quiet weeks |

### By asset readiness

| % | Meaning | Action |
|---|---------|--------|
| 0–30 | Idea only | Research plan |
| 30–60 | Partial | Targeted gathering |
| 60–90 | Almost | Outline |
| 90–100 | Go | Draft |

---

## Views (in a table tool)

**This week**: status = ready, urgency ≠ evergreen, sort by score.  
**Reserve**: status = ready, evergreen, sort by assets %.  
**Research**: status = research, sort by date.  
**Stale sparks**: status = spark, age > 30 days—clean or promote.

---

## Reuse

### One topic, many cuts

Article, short notes, video, micro-posts—see `topic-platform.md`.

### Series

- Themed reviews, interviews, quarterly maps  

### Refresh

- Major product updates  
- New data on old question  
- Performance spike on archive piece  

---

## Health checks (monthly)

| Metric | Healthy | Warning |
|--------|---------|---------|
| Ready count | ~20+ | <10 |
| Evergreen share | ≥~30% | <20% |
| Spark → ready | ≥~30% | <20% |
| Drop rate | ≤~20% | >30% |
| Mean assets | ≥~60% | <50% |
| Ready → shipped | ≤~7 days typical | >14 days stuck |

---

*From topic-mining/topic-management.md, expanded | 2026-03-01*
