# Context length and thread splits

> When you see these signals, **suggest** starting a fresh chat. Honor the user if they prefer to continue.

## Signals

### 1 — Phase change

Examples: research → drafting, drafting → heavy edit, body → spin-off assets.

**Suggest**: “[Phase A] is done. [Phase B] may be cleaner in a new thread to keep context small and responses fast. Continue here if you prefer.”

### 2 — Large cumulative work

Rough thresholds: many searches, many file reads/writes, or a very long draft in one thread.

**Suggest**: “This thread is large; new tasks might be faster in a fresh chat. We can still refine this artifact here.”

### 3 — New ask after closure

Phrases like “also add…”, “one more thing…”

**Suggest**: “This add-on fits a new thread because prior context is heavy. Say ‘continue here’ to stay.”

## Practices

| Pattern | Suggestion |
|---------|------------|
| Topic research then write | Split |
| Article then separate asset pack | Split |
| Draft then small tweaks | Same thread OK |
| Unrelated pieces | Separate threads |

## Rules for the assistant

1. Propose splits when signals appear—do not hide the option.  
2. If the user insists on the same thread, proceed without nagging.  
3. Never block work for this advice alone.

*Version 1.0 · 2026-01-31*
