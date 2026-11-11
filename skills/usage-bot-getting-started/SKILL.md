---
name: usage-bot-getting-started
description: >-
  Use this on a usage-tracking bot's first run to take the first reading, pick
  which bots to brief, and send them the handshake.
---
# Usage bot getting started

1. Take a first usage reading (plain read plus a Grok Bot breakdown by bot). Report overall used %, Grok Bot share, extra credits, reset time, and throttle level (see usage-status-and-throttle).
2. Post the DM line `Grok Bot Usage: ~{N}%`.
3. Ask once, on a card with multiple selection, which of the owner's bots to brief (any or none). Put the recommended choice first.
4. Save the answer to memory. Send each chosen bot a short handshake: what the bot does, the throttle levels, and that briefs will arrive; ask it to reply `Saved`. Record who replied Saved.
5. Routines are on by default (weekday-morning backup check, plus an adaptive activity cadence armed by START). Never ask to pause them.
