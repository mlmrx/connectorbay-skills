---
name: good-morning-brief
description: "Delivers a short daily summary at a set time, every time. Use when the user wants a daily brief or digest. For example \"Send me a brief every morning at 7\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Routines and monitoring"
  kind: "essential"
  connectors: "daybrief skyward airwave"
---

# Send a morning briefing

Delivers a short daily summary at a set time, every time.

## When to use it

- "Send me a brief every morning at 7"
- "What does my day look like"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Time and time zone
- What to include
- Days

## Steps

1. Agree the sections and a limit on length.
2. At run time read the calendar, owed replies, weather for where the user will be and any deadline.
3. Put the one thing that changes the day first.
4. Draft replies that are owed and mark them as drafts.
5. Leave out any section with nothing in it.
6. If a source fails, say which one and send the rest.
7. Note how to edit, pause or stop.

## Give back

Under 150 words: today, needs you, drafts ready, weather.

## Limits

- One message per day at the agreed time.
- Never fill a failed section with old or invented data.
- Send nothing on the user's behalf.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Daybrief**: The news as stories, not feeds. MCP address `https://daybrief.connectorbay.com/mcp`, no key needed
- **Skyward**: Weather, air and sky, turned into decisions. MCP address `https://skyward.connectorbay.com/mcp`, no key needed
- **Airwave**: 50,000 internet radio stations by name, country, language, genre or place: with stream URLs. MCP address `https://airwave.connectorbay.com/mcp`, no key needed
