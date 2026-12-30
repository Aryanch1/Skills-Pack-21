---
name: Workflow Automation Quote Builder Planner
description: "Builds a quote structure for an automation build: phases, assumptions, client responsibilities, and what triggers a requote. Trigger with /workflow-automation-quote-builder-planner, or in plain words such as use Workflow Automation Quote Builder Planner for this. Help trigger: /workflow-automation-quote-builder-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Workflow Automation Quote Builder Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Builds a quote structure for an automation build: phases, assumptions, client responsibilities, and what triggers a requote.

## How to trigger this skill

**Command style**

- `/workflow-automation-quote-builder-planner`
- `/workflow-automation-quote-builder-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Workflow Automation Quote Builder Planner for this"
- "Builds a quote structure for an automation build: phases, assumptions, client responsibilities, and what triggers a requote."
- "Run /workflow-automation-quote-builder-planner on my details"

**Help style** - hear what this skill does without running it:

- `/workflow-automation-quote-builder-planner help`
- "What does /workflow-automation-quote-builder-planner do?"
- "What does this skill do?"
- "Explain the Workflow Automation Quote Builder Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. scoped workflow and acceptance tests
2. systems and access the client must provide
3. timeline constraints from both sides

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Split the build into phases each ending in a client checkable result.
2. Write assumptions and client responsibilities beside each phase, not buried at the end.
3. Name requote triggers: new systems, new data sources, or changed approval rules.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
WORKFLOW AUTOMATION QUOTE BUILDER PLANNER RESULT
Phases: <...>
Client responsibilities: <...>
Assumptions: <...>
Requote triggers: <...>
```

## Honesty rules

- Never hide assumptions to win the job; a quote that surprises the client later is a failed quote.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two phase clinic automation, client provides access, timeline four weeks.

Output:

```
WORKFLOW AUTOMATION QUOTE BUILDER PLANNER RESULT
Phases: Phase one enquiry drafting, phase two reminder sequence, each with its own acceptance test.
Client responsibilities: Provide form access and one staff reviewer within two business days of each phase.
Assumptions: Existing email system stays; no migration inside this quote.
Requote triggers: Adding phone handling or a second location triggers a written requote.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
