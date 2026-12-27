---
name: password-cleanup
description: "Moves the user from reused passwords to a manager and two-step login. Use when the user reuses or forgets passwords."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Safety and privacy"
  kind: "essential"
  connectors: "passwordaudit twofactorguide"
---

# Clean up passwords

Moves the user from reused passwords to a manager and two-step login.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- Devices
- Current method

## Steps

1. Choose a password manager.
2. Start with email, bank and phone account.
3. Create unique passwords.
4. Turn on two-step login with recovery codes.
5. Do ten accounts a week.

## Give back

Plan by week.

## Limits

- Never type passwords into the chat.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **PasswordAudit**: Password-reuse risk score, credential-stuffing explainer, and a password-manager migration guide. MCP address `https://passwordaudit.connectorbay.com/mcp`, no key needed
- **TwoFactorGuide**: 2FA method comparison, backup-code practices, and a real RFC 6238 TOTP generator/validator. MCP address `https://twofactorguide.connectorbay.com/mcp`, no key needed
