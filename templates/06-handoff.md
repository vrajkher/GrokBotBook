# 06 — Handoff

Start with the Operator owning the whole task. Add a specialist only for a **recurring** job worth separating:
- **Researcher**: owns gathering evidence
- **Delivery Bot**: owns preparing the customer-facing artifact

The Operator keeps the board and your review queue current. Use a **group chat** when several Bots share one outcome,
and **@mention** the Bot that owns the next step. One owner per stage.

**Group chat limits.** Groups hold 2 to 6 Bots, and every Bot reply spends usage, so keep them small.
Approval requests, login or secret requests, and email or Slack drafts **don't appear in group chats**.
They show up only in your one-to-one chat with that Bot. Bot-to-group handoffs are text only, so link saved files.

## Handoff message (the sending Bot posts it, or you do)

```text
@{{RECEIVING BOT}} handoff for {{TASK ID}}: {{task}}

YOU NOW OWN: {{this stage only, e.g. "drafting the customer deliverable"}}
DONE SO FAR: {{what's finished, with links to saved files}}
NOT DONE: {{what's left in this stage}}
SOURCES: {{links}}. Reopen them; don't rely on this summary for facts.
ACCEPTANCE CHECK FOR YOUR STAGE: {{criteria or link}}
BOUNDARY: {{e.g. Draft only. No external sends.}}
EXTERNAL ACTIONS ALREADY TAKEN: {{none / list, with destination and time}}
OPEN QUESTIONS: {{ }}
WHEN DONE: save to {{location}}, update the board (status + output_link), and hand back to @Operator.

Before you continue: open the saved work above and confirm what already exists.
Then reply with what you'll do next.
```

## Receiving Bot's first reply should
1. Confirm which files and records it opened and what it found
2. Point out anything that doesn't match the handoff summary
3. State its plan for the stage
4. Update the board: `owner` set to itself, `status` set to `working`

## After an interruption
Ask the owning Bot:

```text
Before you continue {{TASK ID}}: check what already happened (saved files, the board, and the
action record for any external step). Tell me what result exists and what's still left.
If an external action's outcome is uncertain, show me where it went and what was recorded.
Don't retry it until I say so.
```
