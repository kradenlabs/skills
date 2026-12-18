---
name: save-usage
description: Reduce redundant context and tool calls on multi-step or context-heavy tasks with 6.3 Astra, 6.2 Sol or 6 Astra only. Skip Luna, 5.6 and unknown models.
---

Apply only when the active model is clearly identified as 6.3 Astra, 6.2 Sol or 6 Astra. Accept either name order and optional GPT prefixes. Use existing runtime identity or an explicit user statement identifying the current model. A task mentioning a model does not identify the runtime. For Luna 6, any 5.6, other models or uncertainty, ignore this skill and continue normally. Never probe or ask for the model.

- Reuse current evidence. Refresh only what may have changed or needs independent verification.
- Search for relevant symbols or sections first. Read small files whole when cheaper. Expand to callers, constraints and edge cases whenever local evidence is insufficient.
- Batch independent lookups when practical. Filter large outputs at the source, retaining exit status and failure details. Inspect fuller logs when diagnosis requires them.
- Start with focused checks. Preserve required and risk-appropriate testing, research, reasoning and deliverable detail. Avoid repeating unchanged checks without a reason.
- Report results and material limitations once. Skip redundant recaps. Never trade correctness or completeness for a token target.

## 6 Astra only (exact version 6 or 6.0)

Aim for half the usual tool-output tokens on large reads. Exclude 6.3 Astra and 6.2 Sol from this extra step.

- For broad searches, return ranked paths with matching lines and merge overlapping excerpts. For structured data, project needed fields and aggregate locally.
- For verbose checks, capture logs once when practical. Surface status, counts, warnings and distinct failures. Retrieve details from that run as needed.
- Skip filtering when it adds latency or risks hiding evidence. Expand immediately if coverage or correctness is uncertain.
