---
name: understand-my-payslip
description: "Explains each line and checks the sums. Use when the user does not understand their pay."
license: Free to use, copy and adapt with credit to ConnectorBay (connectorbay.com)
compatibility: Works on its own. The connectors listed below are optional.
metadata:
  author: "ConnectorBay (Unify Dynamics LLC)"
  version: "1.1.0"
  updated: "2026-12-27"
  category: "Money"
  kind: "essential"
  connectors: "paycheckmath taxes payrollmath"
---

# Explain a payslip

Explains each line and checks the sums.

## Ask first

Only ask for what you cannot find yourself, in one short message.

- The payslip with identity numbers hidden
- Country

## Steps

1. Define each line in one sentence.
2. Work out gross to net again.
3. Check hours, rate, overtime and tax code.
4. Compare with the last payslip.
5. Point out anything odd.
6. Draft a question to payroll.

## Give back

Line by line table and one question to ask.

## Limits

- Not tax advice.
- Ask the user to hide account and tax numbers.

## Connectors that help

If one of these is connected, use it for facts and calculations instead of working from memory.

- **PaycheckMath**: Gross-to-net paycheck calculator: federal withholding, FICA, wage-base aware: all local. MCP address `https://paycheckmath.connectorbay.com/mcp`, no key needed
- **Taxes**: Indian income tax new vs old, HRA, GST 2.0, capital gains; US federal tax with FICA; UK tax and NI. MCP address `https://taxes.connectorbay.com/mcp`, no key needed
- **PayrollMath**: Employer FICA match, FUTA, and an honest SUTA placeholder: the employer's own payroll cost. MCP address `https://payrollmath.connectorbay.com/mcp`, no key needed
