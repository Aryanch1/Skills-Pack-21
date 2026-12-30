---
name: Paid AI Audit Findings Report Planner
description: "Structures a paid AI audit report: findings ranked by payback, evidence for each, and the fixes the client can do without hiring anyone. Trigger with /paid-ai-audit-findings-report-planner, or in plain words such as use Paid AI Audit Findings Report Planner for this. Help trigger: /paid-ai-audit-findings-report-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Paid AI Audit Findings Report Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Structures a paid AI audit report: findings ranked by payback, evidence for each, and the fixes the client can do without hiring anyone.

## How to trigger this skill

**Command style**

- `/paid-ai-audit-findings-report-planner`
- `/paid-ai-audit-findings-report-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Paid AI Audit Findings Report Planner for this"
- "Structures a paid AI audit report: findings ranked by payback, evidence for each, and the fixes the client can do without hiring anyone."
- "Run /paid-ai-audit-findings-report-planner on my details"

**Help style** - hear what this skill does without running it:

- `/paid-ai-audit-findings-report-planner help`
- "What does /paid-ai-audit-findings-report-planner do?"
- "What does this skill do?"
- "Explain the Paid AI Audit Findings Report Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. processes observed during the audit
2. hours and error counts the client provided
3. tools the client already pays for

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Rank findings by payback using client provided hours, showing the arithmetic.
2. Attach evidence to each finding: a sample, a count, or a screenshot reference.
3. Separate do it yourself fixes from done for you work so the report is useful either way.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PAID AI AUDIT FINDINGS REPORT PLANNER RESULT
Top finding: <...>
Evidence: <...>
Do it yourself fix: <...>
Done for you option: <...>
```

## Honesty rules

- Never inflate hours or savings; every figure traces to client records or is labelled an estimate.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Clinic audit: invoice chasing 6 hours weekly, 24 manual reminders last month, accounting tool already owned.

Output:

```
PAID AI AUDIT FINDINGS REPORT PLANNER RESULT
Top finding: Manual invoice chasing takes 6 staff hours weekly; drafting reminders is the fastest payback.
Evidence: Client timesheet sample shows 24 reminders sent last month by hand.
Do it yourself fix: Turn on the existing accounting tool reminder feature, already paid for.
Done for you option: Custom escalation sequence with owner approval before sending.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
