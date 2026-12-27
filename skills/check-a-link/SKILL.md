---
name: check-a-link
description: "Judges a link or QR code without opening it. Use when the user asks if a link, site or code is safe. For example \"Is this link safe\"."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Safety and privacy"
  kind: "essential"
  connectors: "phishspot scamspot scanwise"
---

# Check a link before opening

Judges a link or QR code without opening it.

## When to use it

- "Is this link safe"
- "Should I scan this QR code"

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Where it came from

## Steps

1. Read the real domain from right to left.
2. Compare it with the official one.
3. Look for swapped letters, extra words and short links.
4. Ask whether the message pushes for speed.
5. Find the same page by going to the official site yourself.
6. Say what to do if they already clicked.

## Give back

Safe, suspicious or dangerous, with the reason.

## Limits

- Never open it on the user's device to see.
- No single check proves a site is safe.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **PhishSpot**: Phishing red-flags checklist, URL-inspection guide, and a real lookalike-domain detector. MCP address `https://phishspot.connectorbay.com/mcp`, no key needed
- **Scam Spot**: A hand-curated reference on common tourist-scam patterns, organized by type: never by country. MCP address `https://scamspot.connectorbay.com/mcp`, no key needed
- **Scan Quality**: Get cleaner scans and better OCR: lighting, angle, resolution, and why your last scan came out garbled. MCP address `https://scanwise.connectorbay.com/mcp`, no key needed
