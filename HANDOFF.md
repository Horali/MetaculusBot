# HANDOFF: MetaculusBot

Goal: autonomous Metaculus AI forecasting bot for FutureEval prizes. Public repo: `Horali/MetaculusBot`.
Rules: no AI attribution in commits, Conventional Commits, no secrets (use GitHub secrets and `.env.example`).

## State (2026-12-11)
- Phases 1, 2 DONE (`docs/`). Phase 3 bot code DONE: `main.py` (`nemotron-3-ultra-550b-a55b:free`, cost guard `$0`, 3-97% clamp, 3 samples, Keenable search).
- Metaculus account `SpryAurora` and bot `SpryAurora-bot` (profile `315851`) created.
- `METACULUS_TOKEN` and `OPENROUTER_API_KEY` ($0 limit) set in `.env` and GitHub Secrets (clean ASCII, no BOM).
- `main.py` strips env BOM/whitespace, forces UTF-8 stdout/stderr on Windows, prints summary banner before error raise.
- Verified:
  - Local read-only check (`33121`: 0 open, `minibench`: 0 open) and Keenable search (`10/10` on `bot-testing-area`) PASSED.
  - GitHub Actions run `48805857441` (`Forecast on new AI tournament questions`) PASSED in 30s (`0` open questions; cron `7,27,47 * * * *` is active).
- Limit / blocker: OpenRouter `:free` cap is 50 req/day (today exhausted; resets `2026-12-12 00:00 UTC`). At 3 forecasts + 2 parser validations (~9 calls/question), 50 req covers ~5 questions/day; `bot-testing-area` (10 questions) needs ~90 calls.

## Next steps
1. User decision: keep OpenRouter `:free` (add a free Google Gemini key fallback or reduce calls/question) before MiniBench/Spring 2027 opens.
2. After quota reset (`2026-12-12 00:00 UTC`) or Gemini fallback, run `DRY_RUN=1 uv run python main.py --mode test_questions` and `Test Bot` workflow.
3. Fill participation form (`https://forms.gle/aQdYMq9Pisrf1v7d8`) before Spring 2027 starts (~Jan 2027).
4. Update `TOURNAMENT_URLS` in `main.py` when Spring 2027 rotates in `forecasting_tools`.

## Active tasks
- (none)
