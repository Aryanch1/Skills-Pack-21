---
name: Auto Dub Localization Quality Check Planner
description: "Checks auto dubbed versions of a video for meaning errors, name pronunciation, and jokes that do not survive translation. Trigger with /auto-dub-localization-quality-check-planner, or in plain words such as use Auto Dub Localization Quality Check Planner for this. Help trigger: /auto-dub-localization-quality-check-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Auto Dub Localization Quality Check Planner

Author: Aryanmouli Cherupalli

Theme: Faceless Channel Originality And AI Disclosure 2027

Checks auto dubbed versions of a video for meaning errors, name pronunciation, and jokes that do not survive translation.

## How to trigger this skill

**Command style**

- `/auto-dub-localization-quality-check-planner`
- `/auto-dub-localization-quality-check-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Auto Dub Localization Quality Check Planner for this"
- "Checks auto dubbed versions of a video for meaning errors, name pronunciation, and jokes that do not survive translation."
- "Run /auto-dub-localization-quality-check-planner on my details"

**Help style** - hear what this skill does without running it:

- `/auto-dub-localization-quality-check-planner help`
- "What does /auto-dub-localization-quality-check-planner do?"
- "What does this skill do?"
- "Explain the Auto Dub Localization Quality Check Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. original transcript with names and terms marked
2. dubbed languages enabled
3. a bilingual checker or back translation method

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Flag names, numbers, and idioms in the original as high risk dub points.
2. Back translate the dub at those points and compare meaning, not wording.
3. Decide per language: keep, fix with manual captions, or disable the dub.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AUTO DUB LOCALIZATION QUALITY CHECK PLANNER RESULT
High risk points: <...>
Back translation result: <...>
Decision: <...>
Name check: <...>
```

## Honesty rules

- Never leave a dub live in a language nobody checked when money, health, or safety claims are spoken.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Cooking video with brand name and prices, Spanish and Hindi dubs, friend can back translate Spanish.

Output:

```
AUTO DUB LOCALIZATION QUALITY CHECK PLANNER RESULT
High risk points: Brand name, three prices, and one idiom about breaking the bank.
Back translation result: Prices correct; idiom became literal and confusing in Spanish dub.
Decision: Keep Spanish dub with corrected captions; disable the Hindi dub until checked.
Name check: Creator name pronounced acceptably in both dubs.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
