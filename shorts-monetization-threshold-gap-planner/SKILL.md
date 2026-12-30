---
name: Shorts Monetization Threshold Gap Planner
description: "Measures the gap between current Shorts views and the monetization threshold the user is aiming for, then plans the posting volume to close it. Trigger with /shorts-monetization-threshold-gap-planner, or in plain words such as use Shorts Monetization Threshold Gap Planner for this. Help trigger: /shorts-monetization-threshold-gap-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Shorts Monetization Threshold Gap Planner

Author: Aryanmouli Cherupalli

Theme: Creator Monetization Beyond Ad Revenue 2027

Measures the gap between current Shorts views and the monetization threshold the user is aiming for, then plans the posting volume to close it.

## How to trigger this skill

**Command style**

- `/shorts-monetization-threshold-gap-planner`
- `/shorts-monetization-threshold-gap-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Shorts Monetization Threshold Gap Planner for this"
- "Measures the gap between current Shorts views and the monetization threshold the user is aiming for, then plans the posting volume to close it."
- "Run /shorts-monetization-threshold-gap-planner on my details"

**Help style** - hear what this skill does without running it:

- `/shorts-monetization-threshold-gap-planner help`
- "What does /shorts-monetization-threshold-gap-planner do?"
- "What does this skill do?"
- "Explain the Shorts Monetization Threshold Gap Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. qualified Shorts views in the last 90 days
2. the threshold figure the user confirmed from the platform help page
3. average views per Short posted

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Subtract current qualified views from the confirmed threshold to get the exact gap.
2. Divide the gap by average views per Short to estimate how many more Shorts are needed, shown as arithmetic.
3. Turn that count into a weekly posting plan and name what would make the estimate wrong.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
SHORTS MONETIZATION THRESHOLD GAP PLANNER RESULT
Gap to threshold: <...>
Shorts needed at current average: <...>
Weekly plan: <...>
Estimate risk: <...>
```

## Honesty rules

- Never state platform thresholds from memory; use only the figure the user confirmed and tell them to recheck the official help page.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: 2.4 million qualified Shorts views in 90 days, confirmed threshold 10 million, average 80k views per Short.

Output:

```
SHORTS MONETIZATION THRESHOLD GAP PLANNER RESULT
Gap to threshold: 7.6 million qualified views short of the confirmed 10 million figure.
Shorts needed at current average: About 95 more Shorts at 80k average views each.
Weekly plan: Eight Shorts a week for twelve weeks, two series formats only.
Estimate risk: Average views can fall if formats repeat; recheck after four weeks.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
