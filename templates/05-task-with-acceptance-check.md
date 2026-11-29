# 05 — Task with an acceptance check

Every task says what finished work looks like. Paste a filled-in version into the Operator conversation.

## Generic task

```text
New task: {{TASK ID}} - {{ONE-LINE TASK}}

RESULT: {{the concrete deliverable, its format, and its length}}
OWNER: you (Operator)
SOURCES: {{links}}. Reopen these now; don't rely on memory.
DEADLINE: {{date}}, or "next check-in"

ACCEPTANCE CHECK (report pass/fail for each before you call it done):
1. {{criterion}}
2. {{criterion}}
3. {{criterion}}

BOUNDARY: Prepare and draft only. Don't send, publish, buy, or contact anyone.
If something here needs an external action, put it on the board as "awaiting approval" and stop.

If a source is missing or the brief has "unknown" in a field you need, mark the task "blocked"
and tell me exactly what you need. Don't fill in the gap yourself.

When done: save the deliverable, link it here, update the board, and tell me the next decision I need to make.
```

## Product launch

```text
New task: L-001 - Prepare the launch of {{OFFER NAME}}

RESULT: One launch-plan doc containing:
  a) offer summary (name, price, what's included, terms)
  b) target audience and the main problem it solves
  c) a launch announcement draft for each channel: {{e.g. email, X post, LinkedIn post}}
  d) a 2-week launch timeline
  e) a list of every factual claim in the drafts, each with its source
OWNER: you (Operator)
SOURCES: company brief {{link}}, offer doc {{link}}, approved examples {{links}}.
Reopen them now.

ACCEPTANCE CHECK:
1. The offer, price, and terms match the offer doc exactly. Quote the source line for each.
2. Every factual claim has supporting evidence linked in section (e). No claims from the "never make" list.
3. The writing follows the approved examples in tone and length. Name which example you modeled each draft on.
4. The final doc opens from a link in this conversation.
5. The board shows L-001 as "awaiting approval", and next_decision names the decision I need to make.

BOUNDARY: Draft only. Don't post, email, schedule, or publish anything.
```

## Other acceptance checks to swap in

**Client delivery**
- Every item in the agreed scope of work ({{link}}) is delivered, or flagged as missing with a reason
- All required files are present, in the agreed formats, named per convention: {{convention}}
- Nothing out of scope was added without being flagged
- A cover note for the client is drafted, not sent

**Expense preparation**
- Every line item links to its source receipt
- Totals reconcile with the records ({{bank/ledger export}}). Show the difference, which should be 0
- Uncategorized or unclear items are listed separately, not guessed
- The period covered is stated, and any missing receipts are listed

**Research brief**
- Each finding cites a source with its date. Sources older than {{N}} months are flagged
- Facts are kept apart from the Bot's inferences
- It answers the specific question: {{question}}
- It ends with open questions and the confidence level of each finding
