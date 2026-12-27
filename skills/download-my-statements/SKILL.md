---
name: download-my-statements
description: "Gathers documents from several accounts into named folders. Use when the user needs statements for tax, a loan or records."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Documents and files"
  kind: "essential"
  connectors: "filehealth"
---

# Collect statements and bills

Gathers documents from several accounts into named folders.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Which accounts and period

## Steps

1. List each account and what is needed.
2. Let the user sign in themselves.
3. Download each document for the period.
4. Name files by date, company and type.
5. Check for gaps by month.
6. Put them in one folder with an index.
7. Sign out.

## Give back

Folder index with missing items.

## Limits

- Never ask for or save passwords.
- Keep the files in the user's own storage.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **FileHealth**: Real format tradeoffs, a 270+ entry MIME lookup table, and rough file-size estimates. MCP address `https://filehealth.connectorbay.com/mcp`, no key needed
