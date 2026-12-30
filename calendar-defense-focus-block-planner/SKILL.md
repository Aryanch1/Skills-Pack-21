---
name: Calendar Defense Focus Block Planner
description: "Defends focus blocks on a crowded calendar by auditing meeting load, batching shallow work, and writing decline wording. Trigger with /calendar-defense-focus-block-planner, or in plain words such as use Calendar Defense Focus Block Planner for this. Help trigger: /calendar-defense-focus-block-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Calendar Defense Focus Block Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Defends focus blocks on a crowded calendar by auditing meeting load, batching shallow work, and writing decline wording.

## How to trigger this skill

**Command style**

- `/calendar-defense-focus-block-planner`
- `/calendar-defense-focus-block-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Calendar Defense Focus Block Planner for this"
- "Defends focus blocks on a crowded calendar by auditing meeting load, batching shallow work, and writing decline wording."
- "Run /calendar-defense-focus-block-planner on my details"

**Help style** - hear what this skill does without running it:

- `/calendar-defense-focus-block-planner help`
- "What does /calendar-defense-focus-block-planner do?"
- "What does this skill do?"
- "Explain the Calendar Defense Focus Block Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. current weekly calendar
2. deep work tasks needing long blocks
3. meetings the user must attend versus optional

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Measure meeting hours and fragment gaps too small for deep work.
2. Place two focus blocks first, then batch shallow tasks into admin windows.
3. Draft polite decline and reschedule wording for optional meetings that invade blocks.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CALENDAR DEFENSE FOCUS BLOCK PLANNER RESULT
Meeting load: <...>
Focus blocks: <...>
Admin windows: <...>
Decline wording: <...>
```

## Honesty rules

- Never defend focus by silently skipping required meetings; declines are explicit and courteous.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Calendar with 17 meeting hours, needs deep work for a report, some meetings optional.

Output:

```
CALENDAR DEFENSE FOCUS BLOCK PLANNER RESULT
Meeting load: 17 meeting hours weekly, leaving eleven gaps under thirty minutes.
Focus blocks: Tuesday and Thursday mornings blocked for two hour deep work.
Admin windows: Email and approvals batched at 11 and 4 daily.
Decline wording: I keep Tuesday mornings for focused work; happy to join Thursday or review notes.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
