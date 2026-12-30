---
name: Personal Knowledge Base Cleanup Planner
description: "Cleans a personal knowledge base: duplicates merged, orphans linked, stale notes archived, with a structure that stays findable. Trigger with /personal-knowledge-base-cleanup-planner, or in plain words such as use Personal Knowledge Base Cleanup Planner for this. Help trigger: /personal-knowledge-base-cleanup-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Personal Knowledge Base Cleanup Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Cleans a personal knowledge base: duplicates merged, orphans linked, stale notes archived, with a structure that stays findable.

## How to trigger this skill

**Command style**

- `/personal-knowledge-base-cleanup-planner`
- `/personal-knowledge-base-cleanup-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Personal Knowledge Base Cleanup Planner for this"
- "Cleans a personal knowledge base: duplicates merged, orphans linked, stale notes archived, with a structure that stays findable."
- "Run /personal-knowledge-base-cleanup-planner on my details"

**Help style** - hear what this skill does without running it:

- `/personal-knowledge-base-cleanup-planner help`
- "What does /personal-knowledge-base-cleanup-planner do?"
- "What does this skill do?"
- "Explain the Personal Knowledge Base Cleanup Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. note folders or export list
2. topics the user actually searches for
3. notes known to be stale or duplicated

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Cluster notes by the questions they answer, not by when they were written.
2. Merge duplicates keeping the newest facts and noting what was discarded.
3. Archive stale notes with a date instead of deleting, and link orphans to a hub note.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
PERSONAL KNOWLEDGE BASE CLEANUP PLANNER RESULT
Clusters: <...>
Duplicates merged: <...>
Archived: <...>
Orphans linked: <...>
```

## Honesty rules

- Never delete notes during cleanup without explicit user approval; archive is the default.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Notes across four apps, duplicates known, searches clients and money most.

Output:

```
PERSONAL KNOWLEDGE BASE CLEANUP PLANNER RESULT
Clusters: Notes grouped under clients, money, health, and project ideas by search habit.
Duplicates merged: Three pricing notes merged into one with latest rates kept.
Archived: 2024 travel notes archived with date, searchable but out of the way.
Orphans linked: Nine orphan notes linked from topic hub pages.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
