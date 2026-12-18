# Forecasting Bot

A bot for the Metaculus AI forecasting tournament (FutureEval). It starts from Metaculus's official
[metac-bot-template](https://github.com/Metaculus/metac-bot-template) (commit `59fd2fa`, December 2026).
The original setup guide is kept in [TEMPLATE_README.md](TEMPLATE_README.md).

## How the bot works

```mermaid
flowchart TD
    A["⏰ GitHub Actions schedule<br/>every 20 min"] --> B["Fetch open questions<br/>AI tournament + MiniBench"]
    B --> C{"Already forecast<br/>this question?"}
    C -- yes --> Z["Skip"]
    C -- no --> D["Research<br/>1 report per question"]
    D --> E{"Question type?"}
    E -- binary --> F1["Binary prompt"]
    E -- multiple choice --> F2["Multiple choice prompt"]
    E -- numeric --> F3["Numeric prompt"]
    E -- date --> F4["Date prompt"]
    F1 & F2 & F3 & F4 --> G["Run the forecaster 5 times<br/>main LLM writes its reasoning"]
    G --> H["Parser LLM pulls the number<br/>out of each answer"]
    H --> I["Combine the 5 forecasts into one"]
    I --> J["Post forecast + reasoning<br/>to Metaculus"]
```

How "combine the 5 forecasts" works depends on the question type. This happens inside the
`forecasting-tools` package, not in this repo:

| Question type | How the 5 forecasts are combined | Extra rule |
|---|---|---|
| Binary (yes/no) | Median | Each forecast is clipped to 1% to 99% before combining |
| Multiple choice | Mean of each option's probability | |
| Numeric / date | Median of the curves, point by point | Metaculus needs a 201-point curve that only rises |

## Where each box lives in the code

Use this when you want to change one step without reading all 786 lines of `main.py`.

| Box in the diagram | Where to change it |
|---|---|
| Schedule | `.github/workflows/run_bot_on_tournament.yaml` (the `cron` line) |
| Which tournaments | `main.py:747` (`if run_mode == "tournament"`) |
| Research: which source | `main.py:132` (`run_research`) and the `researcher` model in the `llms=` block |
| Research: the prompt | `main.py:170` (`_get_research_prompt`) |
| Binary prompt | `main.py:196` |
| Multiple choice prompt | `main.py:265` |
| Numeric prompt | `main.py:342` |
| Date prompt | `main.py:438` |
| Number of forecaster runs | `main.py:715` (`predictions_per_research_report=5`) |
| Which LLMs | `main.py:721` (the commented-out `llms=` block) |

## Setup checklist

1. **Add secrets** in GitHub: Settings > Secrets and variables > Actions > Secrets.
   - `METACULUS_TOKEN`: from your bot account on the [tournament page](https://www.metaculus.com/futureeval/participate/).
   - `OPENROUTER_API_KEY`: Metaculus gives out free credits through its participation form.
2. **Smoke test:** Actions tab > Test Bot > Run workflow. This forecasts on the bot-testing-area
   tournament. Switch to your bot account on Metaculus to see the results.
3. **Turn on the schedule:** under Settings > Secrets and variables > Actions > Variables, add
   `BOT_ENABLED` with the value `true`. Until you do this, the 20-minute and Metaculus Cup runs
   are skipped. This stops GitHub from sending you a failed-run email every 20 minutes before the
   keys exist. (This switch is our change. The upstream template runs as soon as Actions are on.)
4. **Fill in the participation form** linked in [TEMPLATE_README.md](TEMPLATE_README.md) before
   submitting forecasts.

To run it on your own machine instead, see "Run/Edit the bot locally" in the template README.

## Starting defaults to question

These are the template's choices, not tested decisions for this bot:

- **The main model is `gpt-4o`** (picked by `forecasting-tools` when only an OpenRouter key is set).
  It's an old model by now. Pinning a newer one in the `llms=` block is the cheapest upgrade.
- **Research goes through `gpt-4o-search-preview`** on OpenRouter, unless you add an AskNews or
  Perplexity key, which take priority.
- **One research report per question.** All 5 forecaster runs read the same research, so the
  runs mostly differ in wording, not in the evidence they saw.
- **The binary prompt leans on the status quo** ("the world changes slowly most of the time").
  That's a reasonable prior, but it's a choice you can test.
