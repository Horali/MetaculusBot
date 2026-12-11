# MetaculusBot

Autonomous forecasting bot for the Metaculus FutureEval tournaments. Built on the official `metac-bot-template`.
Free-only by default: free-tier Google Gemini Flash-Lite (`GEMINI_API_KEY`), with OpenRouter `:free` fallback, plus keyless Keenable web search.

## Settings (env vars or GitHub repo Variables)
- `BOT_MODEL`, `BOT_PARSER_MODEL`: defaults to `gemini/gemini-3.5-flash-lite` and `gemini/gemini-3.1-flash-lite` when `GEMINI_API_KEY` is set (500 free RPD each), else `openrouter/nvidia/nemotron-3-ultra-550b-a55b:free`.
- `BOT_RPM_LIMIT`: default `10` requests/minute per model (stays within Gemini's 15 RPM free limit).
- `MAX_MONTHLY_USD`: default `0`. The bot refuses to start with a non-free model while this is 0.
- `DRY_RUN=1`: do not post to Metaculus.
- Binary forecasts are clamped to 3%-97%. 3 forecasts per question, aggregated by the template.

## Setup (one time)
1. Make a human Metaculus account. Settings > My Forecasting Bots > Create Bot. Copy the token.
2. Create a free-tier Google Gemini API key (https://aistudio.google.com/apikey) with no billing attached, or a free OpenRouter key (https://openrouter.ai/keys).
3. Add GitHub secrets: `gh secret set METACULUS_TOKEN` and `gh secret set GEMINI_API_KEY` (or `OPENROUTER_API_KEY`).
4. Run the "Test Bot" workflow (bot-testing-area); `.github/workflows/run_bot_on_tournament.yaml` runs on a 20-minute cron.

## Local run
```
cp .env.example .env   # fill in values
DRY_RUN=1 uv run python main.py --mode test_questions
uv run python main.py            # live: tournament + MiniBench
```

## Schedule
`.github/workflows/run_bot_on_tournament.yaml` runs every 20 minutes and skips questions already forecasted.
