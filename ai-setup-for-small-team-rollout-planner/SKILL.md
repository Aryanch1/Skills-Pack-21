---
name: AI Setup For Small Team Rollout Planner
description: "Plans rolling out AI tools to a small team: who gets what first, shared prompt library, and guardrails everyone signs. Trigger with /ai-setup-for-small-team-rollout-planner, or in plain words such as use AI Setup For Small Team Rollout Planner for this. Help trigger: /ai-setup-for-small-team-rollout-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# AI Setup For Small Team Rollout Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Plans rolling out AI tools to a small team: who gets what first, shared prompt library, and guardrails everyone signs.

## How to trigger this skill

**Command style**

- `/ai-setup-for-small-team-rollout-planner`
- `/ai-setup-for-small-team-rollout-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Setup For Small Team Rollout Planner for this"
- "Plans rolling out AI tools to a small team: who gets what first, shared prompt library, and guardrails everyone signs."
- "Run /ai-setup-for-small-team-rollout-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-setup-for-small-team-rollout-planner help`
- "What does /ai-setup-for-small-team-rollout-planner do?"
- "What does this skill do?"
- "Explain the AI Setup For Small Team Rollout Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. team size and roles
2. tools already licensed
3. tasks each role repeats weekly

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Start with one role and one task as the pilot instead of licensing everyone at once.
2. Build a shared prompt library from the pilot wins, named by task not by person.
3. Write guardrails: what data never enters a tool, and who reviews customer facing output.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI SETUP FOR SMALL TEAM ROLLOUT PLANNER RESULT
Pilot: <...>
Prompt library: <...>
Guardrails: <...>
Rollout gate: <...>
```

## Honesty rules

- Never roll out to the whole team before a pilot proves value and safety on real work.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Team of nine, two tools licensed, front desk and billing repeat weekly tasks.

Output:

```
AI SETUP FOR SMALL TEAM ROLLOUT PLANNER RESULT
Pilot: Front desk enquiry drafting for two staff, two weeks.
Prompt library: Prompts named by task, such as appointment reminder draft, stored in the team drive.
Guardrails: No patient records in public tools; manager reviews all customer messages.
Rollout gate: Expand to billing only after pilot error rate stays under two percent.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
