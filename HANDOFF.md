# HANDOFF: MetaculusBot

Goal: autonomous Metaculus AI forecasting bot for FutureEval prizes. Repo: private `Horali/MetaculusBot`.
Rules: no AI attribution in commits, Conventional Commits, no secrets (use GitHub secrets and `.env.example`).

## State (2026-12-11)
- Phases 1, 2 DONE (docs/). User approved: PUBLIC repo, FREE models only. Repo is public now.
- Phase 3 code DONE: main.py (free models, cost guard, clamp 3-97%, 3 samples, Keenable search), workflows, README.
- BLOCKED on user: no Metaculus account yet (Chrome not logged in). Needs human signup + CAPTCHA, bot token, OpenRouter key.
- NOT DONE: dry-run, live run, cron enable (needs token). Free OpenRouter limit is about 50 requests/day: watch 429s.

## Next steps
1. User makes account + bot, then `gh secret set METACULUS_TOKEN` / `OPENROUTER_API_KEY`.
2. `DRY_RUN=1 uv run python main.py --mode test_questions`, then run Test Bot workflow.
3. Enable cron; check first live run on MiniBench. Fill participation form (credits).
4. Spring 2027 starts about January: update TOURNAMENT_URLS in main.py if the template rotates.

## Active tasks
- (none)
