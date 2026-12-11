# MetaculusBot

Autonomous forecasting bot for the Metaculus FutureEval tournaments. Built on the official `metac-bot-template`.
Free-only by default: OpenRouter `:free` models, keyless Keenable web search, no paid keys.

## Settings (env vars or GitHub repo Variables)
- `BOT_MODEL`, `BOT_PARSER_MODEL`: default free OpenRouter models.
- `MAX_MONTHLY_USD`: default `0`. The bot refuses to start with a non-free model while this is 0.
- `DRY_RUN=1`: do not post to Metaculus.
- Binary forecasts are clamped to 3%-97%. 3 forecasts per question, aggregated by the template.

## Setup (one time)
1. Make a human Metaculus account. Settings > My Forecasting Bots > Create Bot. Copy the token.
2. Make a free OpenRouter account and key (https://openrouter.ai/keys).
3. Add GitHub secrets: `gh secret set METACULUS_TOKEN` and `gh secret set OPENROUTER_API_KEY`.
4. Run the "Test Bot" workflow (bot-testing-area), then enable the cron workflow.

## Local run
```
cp .env.example .env   # fill in values
DRY_RUN=1 uv run python main.py --mode test_questions
uv run python main.py            # live: tournament + MiniBench
```

## Schedule
`.github/workflows/run_bot_on_tournament.yaml` runs every 20 minutes and skips questions already forecasted.
