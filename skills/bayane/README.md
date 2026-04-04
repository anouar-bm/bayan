# bayane

AI agent skill for querying hospital satisfaction survey data.

## Install

```bash
npx skills add anouar-bm/bayane
```

## What it does

Query patient satisfaction stats, NPS scores, service breakdowns, critical alerts, and PDF reports directly from your AI agent.

## Commands

```bash
bayane stats                  # last 7 days
bayane stats --period 30d
bayane stats --period all
bayane alerts
bayane report --latest
bayane report --date 2026-03-21
```

## npm package

```bash
npm install -g @anouar-bm/bayane
```
