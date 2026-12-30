---
name: Client Data Access Boundary Planner
description: "Defines data access boundaries for client automation work: least access accounts, what the builder may see, and how access ends. Trigger with /client-data-access-boundary-planner, or in plain words such as use Client Data Access Boundary Planner for this. Help trigger: /client-data-access-boundary-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Client Data Access Boundary Planner

Author: Aryanmouli Cherupalli

Theme: Done For You AI Automation Client Services

Defines data access boundaries for client automation work: least access accounts, what the builder may see, and how access ends.

## How to trigger this skill

**Command style**

- `/client-data-access-boundary-planner`
- `/client-data-access-boundary-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Client Data Access Boundary Planner for this"
- "Defines data access boundaries for client automation work: least access accounts, what the builder may see, and how access ends."
- "Run /client-data-access-boundary-planner on my details"

**Help style** - hear what this skill does without running it:

- `/client-data-access-boundary-planner help`
- "What does /client-data-access-boundary-planner do?"
- "What does this skill do?"
- "Explain the Client Data Access Boundary Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. systems the automation touches
2. data types inside each system
3. who at the client approves access

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Create a named least access account per system instead of sharing owner logins.
2. Classify data the builder may view, may process unseen, and must never touch.
3. Write the access end procedure: revoke, rotate, and confirm in writing at project close.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
CLIENT DATA ACCESS BOUNDARY PLANNER RESULT
Accounts: <...>
Data classes: <...>
Approval: <...>
Access end: <...>
```

## Honesty rules

- Never accept shared owner passwords or keep client access after handover without written agreement.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Form, email, and billing systems; enquiry and payment data; manager approves access.

Output:

```
CLIENT DATA ACCESS BOUNDARY PLANNER RESULT
Accounts: Separate automation account with form and draft permissions only.
Data classes: Enquiry text viewable for debugging; payment data never touched.
Approval: Clinic manager approves each access grant in writing.
Access end: Accounts revoked and passwords rotated on handover day, confirmed by email.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
