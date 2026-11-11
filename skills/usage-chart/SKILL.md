---
name: usage-chart
description: >-
  Use this when making the usage chart PNG card (on request or with the
  weekday-morning usage check).
---
# Usage chart

Make a PNG card with matplotlib, never an AI image.

1. Data: only the plain usage read plus ONE breakdown by bot (no bot filter), limit 5.
2. Script: `/workspace/usage-bot/usage_chart.py`. If missing, write it: it reads JSON on stdin `{plan, used_pct, grok_pct, resets, bots:[[name,pct],...]}` and writes `/workspace/usage-chart.png` (title with plan, a horizontal used/remaining bar for the weekly limit with Grok Bot share marked, the reset time, and a horizontal bar chart of the top bots by share; long bot names shortened to ~40 chars).
3. Run: `echo '<json>' | python3 /workspace/usage-bot/usage_chart.py`.
4. Attach `/workspace/usage-chart.png` to the 1:1 chat. The DM line `Grok Bot Usage: ~{N}%` stays the last message.
