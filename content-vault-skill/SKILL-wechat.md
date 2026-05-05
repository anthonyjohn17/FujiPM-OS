# WeChat / long-form article router

> Set `[your channel name]` in your vault config.

## Columns

| Column | Triggers | Style file | Role |
|--------|----------|------------|------|
| **Dialogue** | interview, conversation, Q&A | `platforms/wechat/dialogue.md` | Transcript-style / interview |
| **Deep dive** | analysis, long read, sector map | `platforms/wechat/deep-dive.md` | Evidence-heavy analysis |
| **News brief** | funding, launch, digest | `platforms/wechat/news-brief.md` | Dense news / data |
| **Product review** | review, hands-on, first look | `platforms/wechat/product-review.md` | Honest product narrative |
| **Tutorial** | how-to, steps, guide | `platforms/wechat/tutorial.md` | Instructional long read |
| **Editorial voice** | personal essay, strong POV | `SKILL-wechat-editorial.md` | First-person editorial |

## Flow

1. Detect column from keywords or ask.  
2. Load the matching `platforms/wechat/*.md`.  
3. Confirm topic + angle with the user.  
4. Run `workflows/new-content.md`.  
5. Finish with `checklists/anti-ai-review.md` (adjust strictness per column—see checklist table).
