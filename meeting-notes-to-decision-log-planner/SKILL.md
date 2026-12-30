---
name: Meeting Notes To Decision Log Planner
description: "Turns messy meeting notes into a decision log: what was decided, who owns it, by when, and what was explicitly not decided. Trigger with /meeting-notes-to-decision-log-planner, or in plain words such as use Meeting Notes To Decision Log Planner for this. Help trigger: /meeting-notes-to-decision-log-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Meeting Notes To Decision Log Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Turns messy meeting notes into a decision log: what was decided, who owns it, by when, and what was explicitly not decided.

## How to trigger this skill

**Command style**

- `/meeting-notes-to-decision-log-planner`
- `/meeting-notes-to-decision-log-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Meeting Notes To Decision Log Planner for this"
- "Turns messy meeting notes into a decision log: what was decided, who owns it, by when, and what was explicitly not decided."
- "Run /meeting-notes-to-decision-log-planner on my details"

**Help style** - hear what this skill does without running it:

- `/meeting-notes-to-decision-log-planner help`
- "What does /meeting-notes-to-decision-log-planner do?"
- "What does this skill do?"
- "Explain the Meeting Notes To Decision Log Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. raw meeting notes or transcript
2. attendees and their roles
3. decisions the team thinks were made

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract decisions only where the notes show agreement, not discussion.
2. Attach an owner and date to every action; ownerless actions go back to the group.
3. List open questions separately so they are not mistaken for decisions.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
MEETING NOTES TO DECISION LOG PLANNER RESULT
Decisions logged: <...>
Owners and dates: <...>
Not decided: <...>
Ambiguity flag: <...>
```

## Honesty rules

- Never upgrade discussion into a decision the notes do not support; flag ambiguity instead.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Notes from product meeting, launch and pricing discussed, contractor undecided.

Output:

```
MEETING NOTES TO DECISION LOG PLANNER RESULT
Decisions logged: Launch date moved to March 3; pricing test approved for two weeks.
Owners and dates: Priya owns launch checklist by Friday; Sam owns pricing test readout.
Not decided: Hiring a contractor discussed but not decided; listed as open.
Ambiguity flag: Notes say someone will email legal; owner unassigned and flagged.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
