# HANDOFF: MetaculusBot

Goal: autonomous Metaculus AI forecasting bot for FutureEval prizes. Repo: private `Horali/MetaculusBot`.
Rules: no AI attribution in commits, Conventional Commits, no secrets (use GitHub secrets and `.env.example`).

## State (2026-12-11)
- Phase 1 DONE: `docs/verification.md`. Verdict GO. Indonesia is on Ramp's list. Payout = bank transfer only.
- Phase 2 DONE: `docs/plan.md`. WAITING for the user's yes.
- Phase 3 NOT STARTED. Do not start until the user says yes.

## Key facts
- Fall 2026 closes Jan 6 2027 (mostly closed now). Spring 2027 starts about January. MiniBench: $1k every 2 weeks.
- Template: `Metaculus/metac-bot-template`. Secrets: `METACULUS_TOKEN`, `OPENROUTER_API_KEY`. Fall project ID 33121.
- Credit form closed this season. Free AskNews search. About 80% of bots earn $0.

## Open questions for the user
1. Yes to the plan?
2. Repo public (free Actions minutes) or private with a 60-minute cron?
3. Free models only ($0), or a paid cap of $15 a month?
4. Human steps: Metaculus account, bot token, form, OpenRouter.

## Next steps (after yes)
1. Copy the template into this repo. Add cost guard, 3-sample median, clamp, AskNews.
2. Dry-run on 3 to 5 open questions. 3. Live run once. 4. Cron. 5. README. 6. Update this file.

## Active tasks
- (none yet; phase 3 starts after the user says yes)
