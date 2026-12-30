---
name: Automation Failure Rollback Drill Planner
description: "Designs a rollback drill for a live automation: how staff revert to manual work in minutes and what data to preserve for diagnosis. Trigger with /automation-failure-rollback-drill-planner, or in plain words such as use Automation Failure Rollback Drill Planner for this. Help trigger: /automation-failure-rollback-drill-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Automation Failure Rollback Drill Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Designs a rollback drill for a live automation: how staff revert to manual work in minutes and what data to preserve for diagnosis.

## How to trigger this skill

**Command style**

- `/automation-failure-rollback-drill-planner`
- `/automation-failure-rollback-drill-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Automation Failure Rollback Drill Planner for this"
- "Designs a rollback drill for a live automation: how staff revert to manual work in minutes and what data to preserve for diagnosis."
- "Run /automation-failure-rollback-drill-planner on my details"

**Help style** - hear what this skill does without running it:

- `/automation-failure-rollback-drill-planner help`
- "What does /automation-failure-rollback-drill-planner do?"
- "What does this skill do?"
- "Explain the Automation Failure Rollback Drill Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. automation currently live and its trigger
2. manual fallback process and who runs it
3. data needed to diagnose failures

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Write the manual fallback as numbered steps staff can follow under pressure.
2. Run a timed drill: pause automation, switch to manual, confirm no enquiry is lost.
3. Define the preserve list: failed inputs, timestamps, and draft outputs kept untouched.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AUTOMATION FAILURE ROLLBACK DRILL PLANNER RESULT
Fallback steps: <...>
Drill result target: <...>
Preserve list: <...>
Restart rule: <...>
```

## Honesty rules

- Never restart a failed automation on hope; cause first, test second, restart third.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Live enquiry drafting, manual template fallback, two front desk staff.

Output:

```
AUTOMATION FAILURE ROLLBACK DRILL PLANNER RESULT
Fallback steps: Pause drafting, open the shared enquiry sheet, reply from templates in order received.
Drill result target: Manual mode running within ten minutes of the pause decision.
Preserve list: Failed enquiry, timestamp, and wrong draft saved before any edits.
Restart rule: Automation restarts only after the cause is named and one test passes.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
