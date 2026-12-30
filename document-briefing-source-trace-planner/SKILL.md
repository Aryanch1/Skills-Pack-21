---
name: Document Briefing Source Trace Planner
description: "Briefs a long document with every key point traced to its page or section, so readers can verify instead of trusting a summary. Trigger with /document-briefing-source-trace-planner, or in plain words such as use Document Briefing Source Trace Planner for this. Help trigger: /document-briefing-source-trace-planner help, or ask what does this skill do."
author: Aryanmouli Cherupalli
---

# Document Briefing Source Trace Planner

Author: Aryanmouli Cherupalli

Theme: AI Copilot At Work Meetings Inbox And Docs

Briefs a long document with every key point traced to its page or section, so readers can verify instead of trusting a summary.

## How to trigger this skill

**Command style**

- `/document-briefing-source-trace-planner`
- `/document-briefing-source-trace-planner` followed by the details below

**Plain-words style** - say any of these, or anything that clearly means the same thing:

- "Use Document Briefing Source Trace Planner for this"
- "Briefs a long document with every key point traced to its page or section, so readers can verify instead of trusting a summary."
- "Run /document-briefing-source-trace-planner on my details"

**Help style** - hear what this skill does without running it:

- `/document-briefing-source-trace-planner help`
- "What does /document-briefing-source-trace-planner do?"
- "What does this skill do?"
- "Explain the Document Briefing Source Trace Planner skill"

When help is asked, describe this skill in three to five plain lines - what it takes in, what it gives back, and its main honesty rule - and stop. Do not run the workflow.

If a required input is missing, ask for the missing pieces in one short message and wait. Never invent what the user did not give.

## What you give it

1. the document or its text
2. questions the briefing must answer
3. audience and decision the briefing supports

Optional: tone, length, audience, or deadline preferences.

## Workflow

1. Extract key points with page or section references attached to each.
2. Separate what the document states from what the briefer infers, labelled clearly.
3. End with gaps: questions the document does not answer and where to look next.
4. Produce the result in the exact output format below, complete and in order.
5. Final check: every fact and number traces to the user inputs or arithmetic shown; flag assumptions plainly.

## Output format

Produce exactly this structure:

```
DOCUMENT BRIEFING SOURCE TRACE PLANNER RESULT
Key points traced: <...>
Inference labelled: <...>
Unanswered: <...>
Decision support: <...>
```

## Honesty rules

- Never present inference as document content; trace or label every point.
- Never invent facts, prices, metrics, names, or results the user did not give.
- Never set a price for the user; pricing decisions belong to the owner.
- Never ask for or store passwords, API keys, or tokens; if offered, tell the user not to share them.
- If health, money, law, or safety is touched, add a plain note that this is general information, not professional advice.
- Never promise views, revenue, rankings, or outcomes.

## Trial run

Input: Vendor contract 30 pages, questions on cost and deadline, decision sign or negotiate.

Output:

```
DOCUMENT BRIEFING SOURCE TRACE PLANNER RESULT
Key points traced: Budget cap stated on page 4; deadline in section 2.1.
Inference labelled: Likely vendor shortlist is briefer inference, not stated in text.
Unanswered: Penalty terms absent; ask legal before signing.
Decision support: Briefing ends with sign, negotiate, or reject options and evidence for each.
```

Trial verdict: PASS - output follows the exact format, uses only the trial input, and respects the honesty rules.
