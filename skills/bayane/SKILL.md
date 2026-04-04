---
name: bayane
description: Query hospital satisfaction data using the bayane CLI — stats, scores, NPS, service breakdowns, critical alerts, and PDF reports. Use this skill whenever the user asks about patient satisfaction, hospital scores, survey results, NPS, service performance, critical complaints, or wants to download a report. Trigger even if they phrase it casually like "how are we doing?", "any complaints?", "show me the numbers", or "pull the latest report".
---

# bayane skill

Use the `bayane` CLI to answer questions about hospital satisfaction survey data. Always run the right command, summarize the output clearly, and highlight anything critical.

## Install

```bash
npx skills add anouar-bm/bayane
```

## First-time setup

If `bayane` is not configured, run setup interactively:
```bash
bayane setup
# prompts for API URL and API key (sk_...)
```

Config is saved to `~/.health-survey-rc`. Check current config with:
```bash
bayane whoami
```

## Commands

### Stats
Get satisfaction statistics for a time period:
```bash
bayane stats                  # last 7 days (default)
bayane stats --period 30d     # last 30 days
bayane stats --period all     # all time
```

Output includes:
- Total responses
- Average score (out of 10)
- NPS (Net Promoter Score)
- Per-service breakdown sorted by score
- Critical alerts if any exist

### Alerts
Show only critical alerts from the last 7 days:
```bash
bayane alerts
```

Use this when the user asks specifically about complaints, problems, or urgent issues.

### Reports
Download a daily PDF report:
```bash
bayane report --latest                      # most recent available
bayane report --date 2026-03-21             # specific date (YYYY-MM-DD)
bayane report --output ~/Desktop/report.pdf # custom save path
```

Default save path: `report-<date>.pdf` in current directory.

## How to respond

- **For stats questions**: run `bayane stats` with the appropriate period, then summarize: total responses, average score, NPS, and call out the best and worst performing services.
- **For alert questions**: run `bayane alerts` and list each alert with its service and date. If none, reassure the user.
- **For report requests**: run `bayane report --latest` unless a specific date is given. Confirm where the file was saved.
- **If the CLI isn't set up**: guide the user through `bayane setup` before proceeding.
- **If a command fails**: show the error and suggest checking config with `bayane whoami`.

## Tips

- Periods: `7d`, `30d`, `all` — default is `7d`
- Scores are out of 10; NPS ranges from -100 to +100
- Critical alerts are flagged by the system for low scores or specific complaint types
- Always use the Bash tool to run commands
- Install globally: `npm install -g @anouar-bm/bayane`
