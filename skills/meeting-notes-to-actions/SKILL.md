---
name: meeting-notes-to-actions
description: "Pulls decisions and tasks from a transcript and chases them. Use when the user has notes or a transcript. For example \"Turn this transcript into follow ups\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Calendar and meetings"
  kind: "essential"
  connectors: "minutestaker agendabuilder"
---

# Turn a meeting into follow-ups

Pulls decisions and tasks from a transcript and chases them.

## When to use it

- "Turn this transcript into follow ups"
- "Who has to do what from the meeting"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- The transcript
- Who should get the summary

## Steps

1. List decisions, tasks, owners and dates.
2. Quote the line where each was agreed.
3. Mark tasks with no owner or date.
4. Draft a short message to each person with only their part.
5. Put the user's own tasks in their list.
6. Check open ones in a few days.

## Give back

Decisions, tasks table and drafts.

## Limits

- Do not assign a task nobody accepted.
- Keep private remarks out of the summary.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Minutes Taker**: Structured meeting minutes, action-item parsing, and a capture/don't-capture checklist. MCP address `https://minutestaker.connectorbay.com/mcp`, no key needed
- **Agenda Builder**: Computed meeting agendas: phase-by-phase time allocation for 13 meeting types, plus custom topic scheduling. MCP address `https://agendabuilder.connectorbay.com/mcp`, no key needed
