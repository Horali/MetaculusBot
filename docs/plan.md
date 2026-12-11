# Plan: autonomous Metaculus forecasting bot

## Goal
Enter the Spring 2027 FutureEval season (starts about January 2027) with a bot that runs alone. Test it first on MiniBench (new round every 2 weeks) and the Metaculus Cup.

## Design
1. Fork-style start from `Metaculus/metac-bot-template` (MIT, Python). Keep its question fetch, submit and comment code.
2. Research step: AskNews free tier (1k calls a month) plus a search-enabled model. Cap research to 2 calls per question.
3. Forecast step: run 3 cheap model calls per question, then take the median. This gives a stable result for low cost.
4. Calibration tweaks: shrink extreme probabilities toward 0.03 to 0.97. Binary questions: clamp. Numeric and multiple choice: use the template code.
5. Comment: write the real reasoning as a private comment on every question (the rule needs it).
6. Cost guard: log cost per question. Stop the run when the monthly cap is hit. Default cap = $0 (free models only). Cap can be raised by one setting.
7. Dry-run mode: no submit. Used for tests on open questions.

## Model choice
- Free path: free OpenRouter models plus any donated credits (about $100, Spring 2027 form).
- Paid path (only if the user agrees): a cheap model such as Gemini Flash or GPT mini class. About $0.02 to $0.10 per question. 100 questions a month = about $2 to $10. Hard cap $15 a month.

## Run on its own
GitHub Actions cron every 20 minutes (the template does this). Public repo minutes are free. A private repo has 2,000 free minutes a month. A short run every 20 minutes may exceed that. Fix: run every 60 minutes, or make the repo public (code is allowed to be inspected anyway, and open-source helps with credits). Decision needed from the user.

## What the user must do (one time, about 15 minutes)
1. Make the human Metaculus account (needs email, maybe CAPTCHA). I can drive the browser until the CAPTCHA.
2. Create the bot in Settings, copy the token. Paste it into GitHub secret `METACULUS_TOKEN` (I give the exact command).
3. Fill the participation form (free credits). Make an OpenRouter account. Paste `OPENROUTER_API_KEY` only if they agree to pay.
4. Later: survey, identity check and bank details for the prize.

## Honest odds
- About 80% of bots win $0. The median bot scores below 0.
- A cheap bot is unlikely to enter the top tail. A realistic chance of any prize is about 5% to 15%. A prize may be $50 to a few hundred dollars.
- Money arrives months later by bank transfer (Ramp) with possible 30% US withholding (unverified).
- Cost to the user: $0 on the free path. Time: about 1 hour of setup.
- Worth doing as a free lottery ticket. Do not count on it as income.

## Phases after your yes
Build the bot, dry-run on 3 to 5 open questions (MiniBench or the Cup), run once live, set the schedule, write README. Never commit secrets.
