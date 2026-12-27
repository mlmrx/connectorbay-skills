---
name: inbox-triage
description: "Sorts unread email into reply now, reply later, read and ignore, with a one-line reason each. Use when the user asks what needs attention in their inbox or wants to catch up on email."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Inbox and messages"
  kind: "essential"
  connectors: "inboxzero phishspot"
---

# Triage my inbox

Sorts unread email into reply now, reply later, read and ignore, with a one-line reason each.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Which accounts and how far back
- Any people who always matter

## Steps

1. List unread threads, newest message per thread only.
2. Mark a thread "reply now" if a person asked the user a direct question, a deadline falls within 48 hours, or money or travel is affected.
3. Mark newsletters, receipts and notifications as read-or-ignore and count them instead of listing them.
4. Draft a one-line suggested reply for each reply-now thread.
5. Flag anything that looks like phishing separately.

## Give back

A short list grouped by action, most urgent first, with sender, ask and deadline.

## Limits

- Do not archive, delete, unsubscribe or send anything without a yes.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Inbox Zero**: Named email-triage methods (Inbox Zero, the 4 D's, batching) plus a decision tree for one email. MCP address `https://inboxzero.connectorbay.com/mcp`, no key needed
- **PhishSpot**: Phishing red-flags checklist, URL-inspection guide, and a real lookalike-domain detector. MCP address `https://phishspot.connectorbay.com/mcp`, no key needed
