---
name: Buyer Onboarding Quickstart Planner
description: "Writes a five minute quickstart for digital product buyers: first win, common setup mistakes, and where to get help. Trigger with /buyer-onboarding-quickstart-planner, or in plain words such as use Buyer Onboarding Quickstart Planner for this. Help trigger: /buyer-onboarding-quickstart-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Buyer Onboarding Quickstart Planner

Author: Aryanmouli Cherupalli

Theme: Digital Products That Keep Selling

Writes a five minute quickstart for digital product buyers: first win, common setup mistakes, and where to get help.

## How to trigger this skill

**Command style**

- `/buyer-onboarding-quickstart-planner`
- `/buyer-onboarding-quickstart-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Buyer Onboarding Quickstart Planner for this"
- "Writes a five minute quickstart for digital product buyers: first win, common setup mistakes, and where to get help."
- "Run /buyer-onboarding-quickstart-planner on my details"

**Help style** - hear what this skill does without running it:

- `/buyer-onboarding-quickstart-planner help`
- "What does /buyer-onboarding-quickstart-planner do?"
- "What does this skill do?"
- "Explain the Buyer Onboarding Quickstart Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. product and its setup steps
2. support questions buyers repeat
3. the first win a buyer should reach

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Sequence setup so the first win lands inside five minutes of opening the file.
2. Turn repeated support questions into a mistakes box beside the relevant step.
3. End with help routes and what information to include when asking.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
BUYER ONBOARDING QUICKSTART PLANNER RESULT
First win: <...>
Mistakes box: <...>
Setup sequence: <...>
Help route: <...>
```

## Honesty rules

- Never bury setup in a long manual; if the first win takes over five minutes, redesign the start.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Order tracker template, buyers overwrite formulas, first win is a calculated total.

Output:

```
BUYER ONBOARDING QUICKSTART PLANNER RESULT
First win: Buyer enters one real order and sees the weekly total calculate.
Mistakes box: Do not type over blue cells; duplicate the file before editing.
Setup sequence: Open, duplicate, enter business name, add first order, check total.
Help route: Reply to the receipt email with a screenshot of the stuck step.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
