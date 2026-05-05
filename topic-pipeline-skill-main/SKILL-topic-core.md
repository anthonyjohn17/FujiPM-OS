# Topic pipeline — core playbook

> **Industrial output needs an industrial topic process.**  
> Not random inspiration—multi-source scanning, fixed cadence, and calibration with data.

---

## System overview

```
Multi-source inputs (8 sources, daily/weekly scans)
    ↓
Weekly topic meeting (filter + rank + lock angle, ~30 min)
    ↓
Confirmed topic + one-sentence core angle
    ↓
Video script (master) → long-form article → short notes → X / Threads-style posts
    ↓
Post-publish metrics → feed the next topic cycle
```

---

## Part 1 — Eight sources

Topics come from active scanning, not waiting for muse. Each source has its own cadence and output type.

### Source 1 — Industry news and trends

| Source | Cadence | Watch for |
|--------|---------|-----------|
| Twitter/X follows | Daily | Launches, debates, founder posts |
| Hacker News | Daily | What engineers discuss |
| Product Hunt | Daily | New products |
| Jike (or similar) AI circles | Daily | Regional AI chatter |
| Tech media (e.g. 36Kr, GeekPark) | Daily | Funding, M&A, reporting |
| GitHub Trending | Weekly | Open-source momentum |
| VC blogs (a16z, Sequoia, etc.) | Weekly | Thesis and forecasts |

**Outputs**: News briefs, trend pieces, funding takes.  
**Examples**: Major model releases, large funding rounds, industry “moments.”

### Source 2 — What reference creators published

| Account | Platform | Cadence |
|---------|----------|---------|
| [Your reference account 1] | As applicable | Weekly |
| [Your reference account 2] | As applicable | Weekly |
| [Extend your list] | | Weekly |

**How to scan**

- What did they publish in the last 7 days?  
- For high-performing pieces: what was the angle? Can you take a different one?  
- What gap can you fill that they did not?  

**Outputs**: Differentiated depth, alternate takes, “reverse-engineered” topic ideas.  
**Rule**: Learn framing, do not copy the same headline and angle.

### Source 3 — High-performing posts from smaller creators

| Channel | How |
|---------|-----|
| Short-video / note apps | Search keywords (e.g. “AI coding”), sort by engagement; note accounts under ~10k followers with strong numbers |
| Long-video sites | Sort by views; note smaller channels that still punch above their weight |
| Other feeds | Search + recommendations at similar scale |

**Why smaller accounts matter**: Big numbers may be follower-driven; strong engagement on a small account signals topic-market fit.

**Outputs**: Topic directions that are already validated by engagement.

### Source 4 — Your own sparks and experience

| Signal | Topic direction |
|--------|-----------------|
| Strong reaction while using a tool | First-impression / review |
| Solved a painful bug | How-to / pitfalls |
| Explained an idea to a friend | Explainer / concept |
| Formed a view on a trend | Opinion / analysis |
| Product decision you lived through | Method / retrospective |

**Capture**: One line + context as soon as it appears—do not wait until it feels “ready.”  
**Store**: e.g. `01 topic pipeline/inspiration-inbox.md` (adjust path to your vault).

### Source 5 — Audience signals

| Channel | What to capture |
|---------|-----------------|
| Comments | “How did you…?” “Any tutorial?” |
| DMs | Direct questions |
| Search autosuggest | Real query intent |
| Communities | Repeated confusion |

**Why it matters**: Demand is already visible—often the highest hit rate.

**Outputs**: Tutorials, playbooks, problem-solving content.

### Source 6 — Sponsored / brand work

| Signal | Action |
|--------|--------|
| Inbound brand | Fit with editorial line? If yes, slot separately. |
| Outbound partnerships | Track in a dedicated list. |

Sponsored topics use a **separate lane** from organic topics. Only take deals where the piece still delivers reader value.

### Source 7 — Your own product or service line

| Offering | Content angle |
|----------|---------------|
| Product A (priority) | Build journal, technical how-tos, product thinking |
| Course / community (if any) | Free lead content to validate interest |
| Other internal bets | Thesis, market checks, lessons |

**Logic**: Content can be top-of-funnel (content → audience → offer). Not every post sells—but some cadence should map to real products.

### Source 8 — Repurposing and follow-ups

| Trigger | Action |
|---------|--------|
| New data on an old topic | Same frame + new material |
| Someone else covered your topic differently | Sequel or response |
| Old post spikes again | Demand still there—refresh or series |
| Major product update | Re-test and re-publish |

**Cadence**: Monthly pass over `04 published archive/` + metrics sheet.

---

## Part 2 — Weekly topic meeting (~30 min)

> Cadence beats motivation. Without a slot, scanning turns into endless browsing.

### When

Once a week—e.g. Monday morning or Sunday evening.

### Inputs (AI can help summarize)

1. This week’s scans (news, benchmarks, small-creator hits)  
2. New lines in your inspiration inbox  
3. Audience signals (comments, DMs, search)  
4. Last week’s performance  
5. Sponsored / business needs  
6. Backlog from the topic pool  

### Step 1 — Candidate list (~10 min)

Build a table:

```markdown
| # | Direction | Source | Urgency | Do I have material? |
|---|-----------|--------|---------|----------------------|
| 1 | ...       | News   | 48h     | First-hand use      |
```

### Step 2 — Quick filter (~5 min)

Three questions per candidate:

1. **Material**: firsthand insight, clear point of view, or enough research—at least one?  
2. **Audience**: Can you name *who* wants this—not “everyone”?  
3. **Angle**: One sentence that states your take—if not, not ready.  

All three → rank. Any miss → pool with a short note why.

### Step 3 — Rank (~10 min)

**Rules**

1. Time-sensitive topics first (launches, news).  
2. If tie, audience-driven beats “I feel like it.”  
3. If still tie, pick where you have the strongest material.  

**Commit to 2–3 topics** for the week—two strong beats five half-done.

### Step 4 — Lock angle (~5 min)

One sentence per confirmed topic:

```markdown
Topic: [event]  
Angle: [your single thesis—what this piece proves or shows]
```

Without a locked angle, drafts drift; multi-platform cuts stay inconsistent.

### Output template

```markdown
# Weekly topics (YYYY-MM-DD)

## Topic 1 (highest priority)
- **Topic**:
- **Core angle**:
- **Source**: news / benchmark / audience / spark / business
- **Urgency**: 24h / this week / evergreen
- **Assets**: ready / need [X]

## Topic 2
...

## Deferred
| Topic | Reason | Next step |
|-------|--------|-----------|
```

---

## Part 3 — Breaking-news fast path

> Breaking items skip the weekly meeting and use a separate lane.

### Severity

| Level | Signal | Response |
|-------|--------|----------|
| **S** | Broad conversation, multi-platform | Video within ~24h |
| **A** | Industry-hot, niche outside | ~48h; confirm angle first |
| **B** | Smaller circle, still useful | Bring to weekly meeting |
| **C** | Mostly personal interest | Inspiration inbox only |

### Three questions (~10 min)

1. Inside my expertise? → No → skip.  
2. Clear angle beyond paraphrasing news? → No → skip.  
3. Can I ship in the window? → No → plan a deeper piece later.  

All yes → highest priority this week; start the video script.

### Guardrails

- At most **one** active breaking thread—do not derail the whole plan.  
- True “S” events are rare; if everything feels “S,” your bar is too low.

---

## Part 4 — Production chain

```
Topic + locked angle
    ↓
Video script (highest information density)
    ↓
  ├── Long article (depth, context, data)
  ├── Short-form notes + images
  ├── Short posts (1–2 punchy lines + link)
  └── Short video cut from master footage
```

**Why video-first**: Forces plain language and demonstration; assets reuse downstream. Adapting down (video → text) is usually faster than the reverse.

**Exceptions**

- Data-heavy, table-heavy topics → long article first, then video outline.  
- Pure essay with no visuals → long article may lead.

**Handoff**: After confirmation, open `../content-vault-skill/SKILL-video.md`, then `../content-vault-skill/workflows/multi-platform.md`.

---

## Part 5 — Metrics feedback

> Without metrics, topic judgment does not improve.

### One row per publish

In e.g. `06 ops/metrics-review.md` (adjust path), within ~48h of publish:

```markdown
| Date | Title | Platform | Topic source | Views | Engagements | Follows | One-line note |
```

After ~20 rows, check:

- News-driven vs audience-driven—which performs better for *you*?  
- Benchmark-inspired vs original—which converts?  
- Which formats (tutorial / opinion / review / trend) your readers prefer?

### Monthly review (~15 min)

1. Best two pieces last month—source and angle?  
2. Worst two—topic problem or execution?  
3. Adjust source mix for next month.  

Write conclusions into your methodology notes for the next meeting.

---

## Part 6 — Topic pool hygiene

The pool is **screened backlog**, not a junk drawer.

**Enter** when at least two of the three filter questions pass but timing or assets block execution.

**Health**

| Metric | Target |
|--------|--------|
| Actionable ideas | ~10–20 |
| Oldest idea | Under ~2 months or explicitly refreshed |
| Evergreen share | ≥ ~30% so quiet news weeks still have options |

**Monthly**: Archive or drop stale items; dropping is signal your judgment improved.

---

## Part 7 — Principles

- **Platform follows the idea**—lock what you say first, then choose channels.  
- **Angle beats headline**—same event, many posts; your angle is experience × expertise × stance.  
- **Cadence beats muse**—weekly meeting is the baseline; sparks are extra.  
- **Data beats gut**—patterns from real rows beat abstract scorecards.  
- **If one sentence cannot lock the angle, do not draft yet.**

---

*Core playbook: multi-source input, video-first chain, metrics loop; simplified scoring in favor of clear filters and cadence.*
