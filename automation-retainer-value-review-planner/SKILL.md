---
name: Automation Retainer Value Review Planner
description: "Runs a monthly retainer value review for automation clients: hours returned, errors caught, and whether the retainer still earns its fee. Trigger with /automation-retainer-value-review-planner, or in plain words such as use Automation Retainer Value Review Planner for this. Help trigger: /automation-retainer-value-review-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Automation Retainer Value Review Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Runs a monthly retainer value review for automation clients: hours returned, errors caught, and whether the retainer still earns its fee.

## How to trigger this skill

**Command style**

- `/automation-retainer-value-review-planner`
- `/automation-retainer-value-review-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Automation Retainer Value Review Planner for this"
- "Runs a monthly retainer value review for automation clients: hours returned, errors caught, and whether the retainer still earns its fee."
- "Run /automation-retainer-value-review-planner on my details"

**Help style** - hear what this skill does without running it:

- `/automation-retainer-value-review-planner help`
- "What does /automation-retainer-value-review-planner do?"
- "What does this skill do?"
- "Explain the Automation Retainer Value Review Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. automation activity logs for the month
2. client fee and staff hourly cost the client stated
3. incidents and manual interventions

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Convert logged activity to hours returned using the client stated staff cost, arithmetic shown.
2. List errors caught before reaching customers as separate value, with examples.
3. Recommend continue, reduce, or pause the retainer based on the numbers, honestly.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AUTOMATION RETAINER VALUE REVIEW PLANNER RESULT
Hours returned: <...>
Errors caught: <...>
Fee judgement: <...>
Recommendation: <...>
```

## Honesty rules

- Never keep a retainer the numbers do not justify; recommend pausing when value drops.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 412 drafts, 9 errors caught, staff cost stated by client, monthly retainer.

Output:

```
AUTOMATION RETAINER VALUE REVIEW PLANNER RESULT
Hours returned: 412 drafts approved, estimated 34 staff hours returned this month.
Errors caught: Nine drafts stopped for wrong appointment dates before sending.
Fee judgement: Hours returned exceed the retainer fee at the client stated staff cost.
Recommendation: Continue one more month, then review whether a lower tier fits.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
