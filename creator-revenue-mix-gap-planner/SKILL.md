---
name: Creator Revenue Mix Gap Planner
description: "Maps a creator income mix across ads, brand deals, shopping, memberships, and products, then finds the single biggest gap to close next quarter. Trigger with /creator-revenue-mix-gap-planner, or in plain words such as use Creator Revenue Mix Gap Planner for this. Help trigger: /creator-revenue-mix-gap-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Creator Revenue Mix Gap Planner

Author: Aryanmouli Cherupalli

Theme: Creator Monetization Beyond Ad Revenue 2027

Maps a creator income mix across ads, brand deals, shopping, memberships, and products, then finds the single biggest gap to close next quarter.

## How to trigger this skill

**Command style**

- `/creator-revenue-mix-gap-planner`
- `/creator-revenue-mix-gap-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Creator Revenue Mix Gap Planner for this"
- "Maps a creator income mix across ads, brand deals, shopping, memberships, and products, then finds the single biggest gap to close next quarter."
- "Run /creator-revenue-mix-gap-planner on my details"

**Help style** - hear what this skill does without running it:

- `/creator-revenue-mix-gap-planner help`
- "What does /creator-revenue-mix-gap-planner do?"
- "What does this skill do?"
- "Explain the Creator Revenue Mix Gap Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. last 90 days income by source
2. audience size and main platform
3. hours per week available for monetization work

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Convert every source to a share of total income and flag any source above sixty percent as concentration risk.
2. Rank the missing or thin sources by fit with the existing audience and effort to first sale.
3. Pick one gap to close in the next quarter with a weekly action and a stop rule.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CREATOR REVENUE MIX GAP PLANNER RESULT
Income mix today: <...>
Biggest gap: <...>
Next quarter move: <...>
Stop rule: <...>
```

## Honesty rules

- Never promise income, views, or platform approval; label every projection as an estimate from the user numbers.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Cooking channel: ads 820 dollars, brand deals 180 dollars in 90 days, 42k subscribers, 5 hours a week.

Output:

```
CREATOR REVENUE MIX GAP PLANNER RESULT
Income mix today: Ads 82 percent, brand deals 18 percent, shopping, memberships, and products at zero.
Biggest gap: Shopping affiliate income fits the existing review videos and needs no new audience.
Next quarter move: Tag two already reviewed products per video for twelve weeks.
Stop rule: Stop and switch to memberships if tagged videos earn nothing after twelve weeks.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
