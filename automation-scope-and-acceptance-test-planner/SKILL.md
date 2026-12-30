---
name: Automation Scope And Acceptance Test Planner
description: "Writes an automation scope with acceptance tests a client can run themselves, so done means proven, not promised. Trigger with /automation-scope-and-acceptance-test-planner, or in plain words such as use Automation Scope And Acceptance Test Planner for this. Help trigger: /automation-scope-and-acceptance-test-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Automation Scope And Acceptance Test Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Writes an automation scope with acceptance tests a client can run themselves, so done means proven, not promised.

## How to trigger this skill

**Command style**

- `/automation-scope-and-acceptance-test-planner`
- `/automation-scope-and-acceptance-test-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Automation Scope And Acceptance Test Planner for this"
- "Writes an automation scope with acceptance tests a client can run themselves, so done means proven, not promised."
- "Run /automation-scope-and-acceptance-test-planner on my details"

**Help style** - hear what this skill does without running it:

- `/automation-scope-and-acceptance-test-planner help`
- "What does /automation-scope-and-acceptance-test-planner do?"
- "What does this skill do?"
- "Explain the Automation Scope And Acceptance Test Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the workflow to automate, start to finish
2. systems involved and who owns each login
3. what must never happen automatically

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Draw the workflow boundaries: trigger, steps, human checkpoints, and end state.
2. Write acceptance tests as concrete cases with expected results the client can check.
3. List exclusions explicitly so scope creep has a written answer.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AUTOMATION SCOPE AND ACCEPTANCE TEST PLANNER RESULT
Scope boundary: <...>
Acceptance test: <...>
Never automatic: <...>
Exclusions: <...>
```

## Honesty rules

- Never mark work accepted on the builder word alone; the client runs the tests and signs the result.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Enquiry reply drafting for a clinic; form and email systems; nothing sends automatically.

Output:

```
AUTOMATION SCOPE AND ACCEPTANCE TEST PLANNER RESULT
Scope boundary: Starts at new enquiry form, ends at drafted reply awaiting staff approval.
Acceptance test: Submit a test enquiry; draft appears within five minutes with correct name and service.
Never automatic: No reply sends without staff approval; no payment links generated.
Exclusions: Phone calls and insurance questions stay manual in this phase.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
