# narrative-desk-ticker

Best-effort wake source for the private Narrative Desk monitor tick.

## What it does

GitHub Actions `POST`s `https://narrative-desk-6539.apps.grok.bot/api/monitor/tick` with:

- `x-cursor-app-token` → secret `GROK_APP_TOKEN`
- `Authorization: Bearer …` → secret `TICK_SECRET`

Schedules are **best-effort**. GitHub may throttle, delay, or skip cron runs (especially dense `*/5` schedules). This workflow uses several staggered cron lines and retries once on non-2xx (the 2027-01-01 03:38Z failure was HTTP **502**).

The Narrative Desk app also **self-heals** the daily ideas batch: after 8:00 AM America/New_York, any owner page load / authenticated ideas request (and each successful tick) kicks the once-per-day batch if it has not run yet.

## Secrets

| Name | Purpose |
| --- | --- |
| `GROK_APP_TOKEN` | Grok Build personal/team API key that can open the private app |
| `TICK_SECRET` | Monitor tick Bearer secret from Narrative Desk Settings |

## Manual run

Actions → **narrative-desk-tick** → Run workflow.
