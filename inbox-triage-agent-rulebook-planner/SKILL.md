---
name: Inbox Triage Agent Rulebook Planner
description: "Writes the rulebook for an inbox triage assistant: categories, draft permissions, and the messages a human must always see first. Trigger with /inbox-triage-agent-rulebook-planner, or in plain words such as use Inbox Triage Agent Rulebook Planner for this. Help trigger: /inbox-triage-agent-rulebook-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Inbox Triage Agent Rulebook Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Writes the rulebook for an inbox triage assistant: categories, draft permissions, and the messages a human must always see first.

## How to trigger this skill

**Command style**

- `/inbox-triage-agent-rulebook-planner`
- `/inbox-triage-agent-rulebook-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Inbox Triage Agent Rulebook Planner for this"
- "Writes the rulebook for an inbox triage assistant: categories, draft permissions, and the messages a human must always see first."
- "Run /inbox-triage-agent-rulebook-planner on my details"

**Help style** - hear what this skill does without running it:

- `/inbox-triage-agent-rulebook-planner help`
- "What does /inbox-triage-agent-rulebook-planner do?"
- "What does this skill do?"
- "Explain the Inbox Triage Agent Rulebook Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. inbox types received weekly
2. senders or topics that are always urgent
3. what the assistant may draft versus only flag

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Define categories by action needed, not by sender alone.
2. Set draft permissions per category: draft freely, draft for approval, or never draft.
3. List always human first triggers: legal, money disputes, and upset customers.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
INBOX TRIAGE AGENT RULEBOOK PLANNER RESULT
Categories: <...>
Draft permissions: <...>
Always human first: <...>
Daily digest: <...>
```

## Honesty rules

- Never let a triage assistant send mail or hide urgent categories inside a digest.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Work inbox with scheduling, receipts, complaints; legal mail rare but critical.

Output:

```
INBOX TRIAGE AGENT RULEBOOK PLANNER RESULT
Categories: Needs reply today, waiting on others, receipts, and newsletters.
Draft permissions: Routine scheduling drafted for approval; complaints flagged only, never drafted.
Always human first: Legal notices and refund disputes surface before any drafting.
Daily digest: One morning summary with counts per category and oldest waiting item.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
