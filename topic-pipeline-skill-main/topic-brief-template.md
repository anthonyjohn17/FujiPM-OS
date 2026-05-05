# Topic brief template

> Standard handoff from the topic pipeline to Content Vault drafting.

---

## Why a brief

```
Brief = output of topic work = input to creation

- Turns a fuzzy idea into a contract for the draft
- Surfaces missing assets before writing
- Reduces mid-draft drift
- Gives AI collaborators clear context
```

---

## Full template

```markdown
---
created: "{YYYY-MM-DD}"
type: "TopicBrief"
status: "Confirmed"
platform: "{newsletter / short-notes / video / ...}"
column: "{depth / news / review / tutorial / editorial / ...}"
priority_score: {number}
deadline: "{YYYY-MM-DD}"
tags: []
---

# Topic brief: {working title}

## 1. Basics

| Field | Content |
|-------|---------|
| **Target platform** | |
| **Column / format** | |
| **Target reader** | Who specifically? |
| **Target publish** | |
| **Urgency** | hot / normal / evergreen |
| **Effort (1–5)** | |

## 2. Core

### Thesis
> One sentence: what this piece argues or proves.

### Angle
> Why this take is yours—not a generic recap.

### Reader payoff
> After reading/watching they can:
> - Know: …
> - Feel: …
> - Do: …

## 3. Assets

### Have
- [ ]

### Need
- [ ]

### Must test / measure
- [ ]

### Vault search (e.g. content library)
> What you reused from structured notes:
- Concepts:
- Quotes / lines:
- High-performing past drafts (structure reference):
- Your prior notes:

## 4. Structure sketch

### Opening hook
> e.g. tension, scene, question, timely fact.

### Body (outline level)
1.
2.
3.
4.

### Close
> e.g. takeaway, next step, open question.

## 5. Title options
1.
2.
3.

## 6. Visual plan
> How many images or shots? Where?
- [ ] Open:
- [ ] Core demo / UI:
- [ ] Data / comparison:

## 7. Scoring (optional)

| Dimension | /5 | Weighted |
|-----------|-----|----------|
| Urgency ×2 | | |
| Fit ×2 | | |
| Demand ×1.5 | | |
| Differentiation ×1.5 | | |
| Assets ×1 | | |
| Effort vs payoff ×1 | | |
| **Total** | | **/45** |

### Checks
- [ ] Expertise
- [ ] Reader interest
- [ ] Timing
- [ ] Values
- [ ] Feasibility
- [ ] Differentiation

### Signal
- 🟢 go · 🟡 tighten · 🔴 pause

## 8. Notes
> Links, risks, dependencies.
```

---

## Short form

```markdown
# Topic brief: {title}

- **Platform**:
- **Thesis**:
- **Angle**:
- **Payoff**:
- **Urgency**:
- **Assets**: ready / need […]
- **Titles**: 1. / 2. / 3.
- **Signal**: 🟢 / 🟡 / 🔴
```

---

## Workflow

1. After topic approval, fill this template.  
2. Save under e.g. `01 topic pipeline/in-progress/`.  
3. Pass to `content-vault-skill` to draft.  
4. After publish, archive under `04 published/`.  

---

## Prompt for AI co-drafting

```
Here is my topic brief:
[paste]

Please:
1. Improve the outline
2. List missing research or assets
3. Produce a first-pass draft outline or section list
```

---

*New | 2026-03-01*
