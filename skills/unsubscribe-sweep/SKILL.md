---
name: unsubscribe-sweep
description: "Finds mailing lists the user never opens and prepares a list to unsubscribe from. Use when the user complains about too many emails, newsletters or promotions."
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

# Cut down newsletters

Finds mailing lists the user never opens and prepares a list to unsubscribe from.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Any senders to keep

## Steps

1. Group promotional senders by how often they write.
2. Note which ones the user has opened or bought from recently.
3. Recommend keep, digest or unsubscribe for each.
4. Use the sender's own unsubscribe link or the mail app's button only.
5. Report suspicious senders as spam instead of clicking their links.

## Give back

A ranked list with messages per month saved.

## Limits

- Never click unsubscribe links in messages that look like scams.
- Ask before acting.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **Inbox Zero**: Named email-triage methods (Inbox Zero, the 4 D's, batching) plus a decision tree for one email. MCP address `https://inboxzero.connectorbay.com/mcp`, no key needed
- **PhishSpot**: Phishing red-flags checklist, URL-inspection guide, and a real lookalike-domain detector. MCP address `https://phishspot.connectorbay.com/mcp`, no key needed
