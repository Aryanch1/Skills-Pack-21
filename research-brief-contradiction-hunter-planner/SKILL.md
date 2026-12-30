---
name: Research Brief Contradiction Hunter Planner
description: "Hunts contradictions across research sources before a brief is written, ranking conflicts by how much they change the conclusion. Trigger with /research-brief-contradiction-hunter-planner, or in plain words such as use Research Brief Contradiction Hunter Planner for this. Help trigger: /research-brief-contradiction-hunter-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Research Brief Contradiction Hunter Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Hunts contradictions across research sources before a brief is written, ranking conflicts by how much they change the conclusion.

## How to trigger this skill

**Command style**

- `/research-brief-contradiction-hunter-planner`
- `/research-brief-contradiction-hunter-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Research Brief Contradiction Hunter Planner for this"
- "Hunts contradictions across research sources before a brief is written, ranking conflicts by how much they change the conclusion."
- "Run /research-brief-contradiction-hunter-planner on my details"

**Help style** - hear what this skill does without running it:

- `/research-brief-contradiction-hunter-planner help`
- "What does /research-brief-contradiction-hunter-planner do?"
- "What does this skill do?"
- "Explain the Research Brief Contradiction Hunter Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. sources or notes gathered so far
2. the conclusion the brief leans toward
3. decision the brief will inform

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract comparable claims from each source into one table by topic.
2. Flag direct contradictions and stale figures presented as current.
3. Rank conflicts by decision impact and assign verification for the top ones.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
RESEARCH BRIEF CONTRADICTION HUNTER PLANNER RESULT
Contradictions found: <...>
Stale figure: <...>
Decision impact: <...>
Verification plan: <...>
```

## Honesty rules

- Never average away contradictions or pick the convenient source; surface and rank them.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Five sources on a market, sizes conflict, brief informs market entry.

Output:

```
RESEARCH BRIEF CONTRADICTION HUNTER PLANNER RESULT
Contradictions found: Market size differs threefold between two sources; growth rates conflict.
Stale figure: One source uses 2023 pricing presented as current.
Decision impact: Market size conflict changes the entry decision; verify first.
Verification plan: Check primary regulator data before drafting the recommendation.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
