---
name: Spreadsheet Template Formula Test Planner
description: "Tests every formula in a spreadsheet template against sample data, edge cases, and locked cells before listing it for sale. Trigger with /spreadsheet-template-formula-test-planner, or in plain words such as use Spreadsheet Template Formula Test Planner for this. Help trigger: /spreadsheet-template-formula-test-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Spreadsheet Template Formula Test Planner

Author: Aryanmouli Cherupalli

Theme: Digital Products That Keep Selling

Tests every formula in a spreadsheet template against sample data, edge cases, and locked cells before listing it for sale.

## How to trigger this skill

**Command style**

- `/spreadsheet-template-formula-test-planner`
- `/spreadsheet-template-formula-test-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Spreadsheet Template Formula Test Planner for this"
- "Tests every formula in a spreadsheet template against sample data, edge cases, and locked cells before listing it for sale."
- "Run /spreadsheet-template-formula-test-planner on my details"

**Help style** - hear what this skill does without running it:

- `/spreadsheet-template-formula-test-planner help`
- "What does /spreadsheet-template-formula-test-planner do?"
- "What does this skill do?"
- "Explain the Spreadsheet Template Formula Test Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. template file and its formula list
2. sample data covering a normal month
3. edge cases: zero, negative, blank, and huge values

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Run the normal month sample and verify totals by hand arithmetic.
2. Feed edge cases cell by cell and record where formulas break or mislead.
3. Lock formula cells, leave input cells clearly marked, and add error messages in plain words.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SPREADSHEET TEMPLATE FORMULA TEST PLANNER RESULT
Normal month check: <...>
Edge case breaks: <...>
Locking: <...>
Plain errors: <...>
```

## Honesty rules

- Never list a spreadsheet whose formulas were not tested on edge cases buyers will definitely hit.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Invoice tracker template, sample month ready, blank and zero cases untested.

Output:

```
SPREADSHEET TEMPLATE FORMULA TEST PLANNER RESULT
Normal month check: Invoice totals match hand arithmetic for the sample month.
Edge case breaks: Blank tax rate cell produced a zero total with no warning; now shows enter tax rate.
Locking: Formula cells locked; blue input cells explained on the start sheet.
Plain errors: Divide by zero replaced with add at least one invoice message.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
