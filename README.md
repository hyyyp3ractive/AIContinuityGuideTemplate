# AI Consistency Template

A reusable template to build AI-coded projects with continuity, guardrails, and automation.

## What you get
- Continuity docs (`continuity.md`, `nextsteps.md`)
- API contracts (`CONTRACTS.md`)
- QA checklist (`QA_CHECKLIST.md`)
- Prompts & decision log (`ai/working_prompt.md`, `ai/decision_log.md`)
- CI with type checks, clippy, and contract checks
- Safe continuity sync script

## How to use
1. Click **Use this template** on GitHub to create a new repo.
2. Update `ai/working_prompt.md` to your project.
3. Keep `continuity.md`, `nextsteps.md`, and `ai/decision_log.md` current.
4. Run `scripts/update-continuity.sh` (dry-run) often; push when ready.

## Philosophy
Single source of truth + pinned toolchains + contract checks + strict CI = fewer AI regressions.
