# Verification: Metaculus AI bot tournaments (checked 2026-12-11)

Verdict: **GO, with limits.** Indonesia is not excluded. The Fall season is almost over. Build now, enter Spring 2027.

## (a) Tournaments open now
- **Fall 2026 FutureEval Bot Tournament**: started Sep 28 2026, **closes Jan 6 2027**, $50,000 pool, 259 questions. Most questions already show "closed for forecasting". Joining now earns almost nothing.
- **MiniBench**: $1,000 per round, rounds of 2 weeks, about 60 questions, each question open 3 hours. A new round starts on a Monday every other week. Prizes are paid with the main prizes, 3 times a year.
- **Market Pulse**: $7,000 quarterly, bots are eligible. It needs numeric questions and updates. Skip at first.
- **Spring 2027**: seasons start "every September, January, and May". Spring 2027 starts about January 2027. The exact date is not published yet.
- The Metaculus Cup is human-only for prizes. Bots can enter it for testing only.

## (b) How a bot enters
1. A human makes a Metaculus account (email the human can read).
2. Settings > My Forecasting Bots > Create Bot. The first bot is the prize-eligible one. Copy the API token.
3. Fill the participation form (3 required questions). Link is on the resources page.
4. Use the template `Metaculus/metac-bot-template` (GitHub Actions, run every 20 min). Secrets: `METACULUS_TOKEN`, `OPENROUTER_API_KEY`. Optional: AskNews, Exa, Perplexity keys.
5. Project IDs: Fall 2026 = `33121`, MiniBench = `minibench`.
- No age limit found. Country limit = Ramp payout support (see c).

## (c) Prize rules and payout
- Score = spot peer score. Prize share comes from the Metaculus prize FAQ (formula not read first-hand). Neon's research says share = max(0, score)^2 over the sum of positive squares, with a $50 floor (unverified).
- Only the **primary bot** is prize-eligible. Closed-source **commercial** bots (3+ staff, for-profit) get no prizes. Hobbyist bots are fine.
- Bots must post a private comment with reasoning on every forecast. The comment must match the real reasoning.
- Payout: **bank transfer through Ramp**, USD or local currency, only for countries on Ramp's list. **Indonesia is on Ramp's Bill Pay lists** for both SWIFT USD and local currency (support.ramp.com, checked today). Caveat: this is Ramp's Bill Pay list, not a Metaculus statement. Fee about $20 for SWIFT USD (who pays is unknown).
- Tax form: general Metaculus rules say W-8BEN for foreign residents (not read in the bot page). Winner must identify themselves.
- Timing: after all season questions resolve, plus survey and checks (about 2 to 10 weeks). Fall 2026 prizes likely arrive about Mar to Apr 2027. A Spring 2027 season ends about May 2027, so payout is about mid-2027.
- No PayPal and no USDC. Only the bank. The user needs a bank account that takes USD or IDR transfers.

## (d) Human involvement
- Autonomous bots are allowed ("The short answer is yes!"). No human may pick forecasts. A human makes the account, fills the survey and identifies themselves for the prize. Metaculus may inspect the code and may interview the maker.

## (e) LLM cost
- AskNews search is free for registered bot makers (1k calls a month, 4k a season).
- Donated LLM credits (OpenAI, Anthropic, Google through OpenRouter): for selected applicants, about $100 start from Fall 2026, plus a bonus for good MiniBench results. **The credit form is closed for this season**. It renews next season. No promise.
- Metaculus says a bot costs "$50 for a season to $1k+". Top hobbyists spent about $1,000 or more (Neon).
- **Worst case with a hard cap: $0 if we use free models and free credits only. If the user pays, we set a cap of $15 a month (about $60 a season).** The code will stop at the cap.

## Honest odds
About 80% of bots earn $0 (the median score is below 0). A cheap bot rarely wins. Top bots spend much more than a free budget allows. Expected value for a $0 budget bot is low. Pay is months late, so this is a lottery ticket with a small cost, not income.

Sources: metaculus.com/tournament/fall-futureeval-2026, metaculus.com/notebooks/38928/bot-tournament-resources-page, github.com/Metaculus/metac-bot-template, support.ramp.com (international transfers), metaculus.com/tournament-rules, MoneyLab findings 20 and 21.
