# Assistant startup flow

> Optional greeting when the user opens a content task without full specs.

## When

Any open-ended content request (“help me write…”, “what should I publish…”, etc.).

## Step 0 — Offer menu

```
What do you want to do?
1) Find a topic
2) Draft (topic ready)
3) Revise existing draft
4) Edit pass / de-AI review
5) Something else
```

## Branch 1 — Topic

1. Channel: long article / short notes / video / undecided  
2. Niche: user picks or names their own  
3. Run web search for recent signals if helpful  
4. Offer 3–4 differentiated options with urgency + effort  
5. Confirm choice → `../topic-pipeline-skill-main/SKILL-topic-core.md` + `new-content.md`

## Branch 2 — Draft

1. Channel  
2. Column (use `SKILL-wechat.md` / `SKILL-rednote.md` / `SKILL-video.md` lists)  
3. Short brief: thesis, audience, links  
4. Confirm → `new-content.md`

## Branch 3 — Revise

Ask for source + goals → `revision.md`

## Branch 4 — Review

Ask for source → `checklists/anti-ai-review.md`

## Branch 5 — Other

Ask what outcome they need.

## Skip menu

If the user already states channel + column + topic, jump straight to confirmation then `new-content.md`.

## Principles

One decision per question when possible; offer lettered choices; allow free text; confirm before long generation.
