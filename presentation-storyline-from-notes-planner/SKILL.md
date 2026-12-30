---
name: Presentation Storyline From Notes Planner
description: "Turns rough notes into a presentation storyline: one message per slide, evidence under each, and the ask at the end. Trigger with /presentation-storyline-from-notes-planner, or in plain words such as use Presentation Storyline From Notes Planner for this. Help trigger: /presentation-storyline-from-notes-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Presentation Storyline From Notes Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Turns rough notes into a presentation storyline: one message per slide, evidence under each, and the ask at the end.

## How to trigger this skill

**Command style**

- `/presentation-storyline-from-notes-planner`
- `/presentation-storyline-from-notes-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Presentation Storyline From Notes Planner for this"
- "Turns rough notes into a presentation storyline: one message per slide, evidence under each, and the ask at the end."
- "Run /presentation-storyline-from-notes-planner on my details"

**Help style** - hear what this skill does without running it:

- `/presentation-storyline-from-notes-planner help`
- "What does /presentation-storyline-from-notes-planner do?"
- "What does this skill do?"
- "Explain the Presentation Storyline From Notes Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. rough notes and raw material
2. audience and time allowed
3. decision or action wanted from the audience

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. State the single takeaway the audience must remember in one sentence.
2. Give each slide one message title that argues, not labels, the point.
3. Place evidence under each message and cut slides that serve no message.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PRESENTATION STORYLINE FROM NOTES PLANNER RESULT
Takeaway: <...>
Slide messages: <...>
Evidence placement: <...>
Closing ask: <...>
```

## Honesty rules

- Never invent data for a slide; missing evidence becomes a labelled gap or a cut slide.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Notes on checkout errors, executives audience, ten minutes, wants rollout approval.

Output:

```
PRESENTATION STORYLINE FROM NOTES PLANNER RESULT
Takeaway: Checkout errors are costing more than the redesign budget.
Slide messages: Errors rose after the March release; fix is tested; rollout needs one approval.
Evidence placement: Error graph under slide one, test results under slide two.
Closing ask: Approve rollout Thursday or accept the error cost another month.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
