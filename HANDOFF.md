# HANDOFF: MetaculusBot

Goal: autonomous Metaculus AI forecasting bot for FutureEval prizes. Public repo: `Horali/MetaculusBot`.
Rules: no AI attribution in commits, Conventional Commits, no secrets (use GitHub secrets and `.env.example`).

## State (2026-12-11)
- Bot `SpryAurora-bot` (Metaculus account `SpryAurora`, profile `315851`) is active and verified live.
- Secrets in `.env` and GitHub Secrets (clean ASCII, no BOM): `METACULUS_TOKEN`, Free-tier `GEMINI_API_KEY` (`metaculus-bot` in `Gemini Project`, no billing), and `OPENROUTER_API_KEY` ($0 limit fallback).
- Defaults in `main.py`: `gemini/gemini-3.5-flash-lite` (forecast) + `gemini/gemini-3.1-flash-lite` (parser), 500 RPD / 15 RPM free each, paced at `BOT_RPM_LIMIT=10`, 1 parser validation sample, `$0` free-model allowlist cost guard, keyless Keenable search, 3-97% binary clamp, 3 samples/question.
- Verified:
  - Local dry-run (`DRY_RUN=1`): 9/10 questions succeeded on `bot-testing-area` (only stale `43325` refused by parser guard).
  - GitHub Actions `Test Bot` (`48817122805`, `4m52s`): **9/10 submitted & commented live** on `bot-testing-area` (1 question `46223` hit transient Gemini `503 UNAVAILABLE`).
  - `run_bot_on_tournament.yaml` run `48805857441` passed (`33121` & `minibench` have 0 open questions right now); 20-minute cron (`7,27,47 * * * *`) is active.

## Next steps
1. DONE 2026-12-12: participation form submitted (no credits). Credit form reopens a few weeks before Spring 2027; free Gemini key is enough.
2. When Spring 2027 rotates in `forecasting_tools` (~Jan 2027), update `TOURNAMENT_URLS` in `main.py`.
3. Optional: inspect `SpryAurora-bot` test forecasts on Metaculus (`https://www.metaculus.com/accounts/profile/315851/`).

## Active tasks
- (none)
