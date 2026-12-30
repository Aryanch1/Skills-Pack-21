---
name: AI Automation Client Discovery Call Planner
description: "Prepares a discovery call for selling AI automation services: questions that surface the costly repetitive task and the decision maker. Trigger with /ai-automation-client-discovery-call-planner, or in plain words such as use AI Automation Client Discovery Call Planner for this. Help trigger: /ai-automation-client-discovery-call-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# AI Automation Client Discovery Call Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Prepares a discovery call for selling AI automation services: questions that surface the costly repetitive task and the decision maker.

## How to trigger this skill

**Command style**

- `/ai-automation-client-discovery-call-planner`
- `/ai-automation-client-discovery-call-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use AI Automation Client Discovery Call Planner for this"
- "Prepares a discovery call for selling AI automation services: questions that surface the costly repetitive task and the decision maker."
- "Run /ai-automation-client-discovery-call-planner on my details"

**Help style** - hear what this skill does without running it:

- `/ai-automation-client-discovery-call-planner help`
- "What does /ai-automation-client-discovery-call-planner do?"
- "What does this skill do?"
- "Explain the AI Automation Client Discovery Call Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. client business type and size
2. what the client already said they struggle with
3. call length booked

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Open with the cost of the current manual task in hours and errors, not with tools.
2. Ask who approves spend, who owns the data, and what a win looks like in 30 days.
3. Close with one pilot candidate and a date to present scope, never a price on the call.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
AI AUTOMATION CLIENT DISCOVERY CALL PLANNER RESULT
Opening question: <...>
Decision questions: <...>
Pilot candidate: <...>
Close: <...>
```

## Honesty rules

- Never quote a price before scope is written, and never promise savings the client data has not shown.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Dental clinic, front desk drowning in enquiry emails, 30 minute call booked.

Output:

```
AI AUTOMATION CLIENT DISCOVERY CALL PLANNER RESULT
Opening question: Which task eats the most staff hours every week, and what breaks when it is late?
Decision questions: Who signs off spend, and who owns the customer data involved?
Pilot candidate: Enquiry reply drafting, judged on response time over two weeks.
Close: Scope presented Thursday; no price quoted until scope is written.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
