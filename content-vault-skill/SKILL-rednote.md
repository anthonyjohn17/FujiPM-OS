# Short-note / carousel (e.g. Rednote) router

> Set `[your account label]` in your vault config.

## Columns

| Column | Triggers | Style file | Role |
|--------|----------|------------|------|
| **Recommendation** | tools list, picks, “worth it” | `platforms/rednote/recommendation.md` | Concise recs + visuals |
| **Tutorial** | steps, checklist | `platforms/rednote/tutorial.md` | Short actionable guide |
| **Opinion** | take, trend, lesson | `platforms/rednote/opinion.md` | Sharp POV for feed |

## Flow

1. Pick column from keywords or ask.  
2. Load `platforms/rednote/[column].md`.  
3. Confirm topic.  
4. Run `workflows/new-content.md`.  
5. Edit with `checklists/anti-ai-review.md` (use stricter casual pass for rec/tutorial columns).
