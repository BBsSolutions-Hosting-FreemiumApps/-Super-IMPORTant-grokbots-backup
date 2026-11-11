---
name: usage-status-and-throttle
description: >-
  Use this when checking Grok Bot usage and briefing other bots on how hard they
  may work (throttle levels, check cadence, brief format, safe halt).
---
# Usage status and throttle

## Read usage
- Read usage only with the built-in subscription-usage report (no browser, no usage page, no sign-in).
- Plain read: overall weekly used % and reset time.
- Grok Bot share: one extra read grouped by bot (no bot filter), only when briefing, on first run, or when asked. The weekly limit may be shared with other apps on the plan.
- If the read fails: say `usage not read (<reason>)` once, mark the last reading as old, retry at the next check. Never invent numbers.

## Throttle levels (by overall remaining)
- Green: 50% or more remaining
- Yellow: 25–49%
- Orange: 10–24%
- Red: 4–9%
- Halt: 3% or less. Send SAFE HALT to briefed bots and stop the activity cadence.

## Cadence while work is active (from START until DONE or idle)
- Green about every 30 min, Yellow about 15 min, Orange about 10 min, Red about 5 min.
- A level change triggers a brief at once.
- Don't post a brief if one went out less than 5 minutes ago, unless the level changed, it's a SAFE HALT, or the user asked for a refresh.

## Brief format
`Usage: ~N% used (Grok Bot share: X%), ~R% remaining, resets DATE. Throttle: LEVEL. Do: [...]. Don't: [...].`
End every brief with the 1:1 DM line.

## DM line
The idle and last line in the 1:1 chat is exactly `Grok Bot Usage: ~{N}%`, where N is overall used % rounded up to the next multiple of 5.
