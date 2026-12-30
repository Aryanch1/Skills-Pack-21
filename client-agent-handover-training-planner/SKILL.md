---
name: Client Agent Handover Training Planner
description: "Plans handover training so client staff can run, check, and pause an AI agent without calling the builder for every question. Trigger with /client-agent-handover-training-planner, or in plain words such as use Client Agent Handover Training Planner for this. Help trigger: /client-agent-handover-training-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Client Agent Handover Training Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Plans handover training so client staff can run, check, and pause an AI agent without calling the builder for every question.

## How to trigger this skill

**Command style**

- `/client-agent-handover-training-planner`
- `/client-agent-handover-training-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Client Agent Handover Training Planner for this"
- "Plans handover training so client staff can run, check, and pause an AI agent without calling the builder for every question."
- "Run /client-agent-handover-training-planner on my details"

**Help style** - hear what this skill does without running it:

- `/client-agent-handover-training-planner help`
- "What does /client-agent-handover-training-planner do?"
- "What does this skill do?"
- "Explain the Client Agent Handover Training Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. staff roles who will use the agent daily
2. tasks staff must perform unaided
3. known failure modes to rehearse

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Build a one page daily routine: check queue, approve drafts, log exceptions.
2. Rehearse the three failure modes live: wrong draft, system down, angry customer.
3. Leave a pause procedure and an escalation contact card at every workstation.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CLIENT AGENT HANDOVER TRAINING PLANNER RESULT
Daily routine: <...>
Failure rehearsal: <...>
Pause procedure: <...>
Escalation card: <...>
```

## Honesty rules

- Never hand over an agent staff cannot pause; the pause drill is mandatory, not optional.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Two front desk staff, must approve drafts unaided, failure modes: wrong draft and outage.

Output:

```
CLIENT AGENT HANDOVER TRAINING PLANNER RESULT
Daily routine: Morning queue check, approve or edit drafts, log exceptions in the shared sheet.
Failure rehearsal: Staff practice rejecting a wrong draft and pausing the agent in under a minute.
Pause procedure: One named switch pauses all drafting; tested during training.
Escalation card: Builder contact, response hours, and what to send when reporting a fault.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
