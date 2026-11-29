# 08 — Request a routine

Set the time zone first: **Settings → Bot → Timezone**. Then paste this into the conversation of the Bot that should **own** the job.

## Start with a routine that helps you decide

```text
Set up a routine called "{{ROUTINE NAME}}".

WHEN: {{e.g. every Monday at 8:00 AM}} (my time zone)
WHAT: Run the "{{SKILL NAME}}" skill.
INPUTS: {{links}}. Reopen them on every run; never reuse old data.
OUTPUT: Post a short summary in this conversation, with links to:
  - {{the deliverable, e.g. "this week's review queue"}}
  - items on the board that changed status
  - the decisions I need to make, as questions
BOUNDARY: Prepare only. Don't send, publish, buy, or contact anyone.
IF A SOURCE IS MISSING OR STALE: report the failure and which source failed. Don't use old data.
IF PARTIALLY COMPLETE: say what finished and what didn't, and mark the board.

Show me the routine's owner, schedule, sources, and expected output so I can confirm them.
```

### Example: weekly review pack
```text
Set up a routine called "Weekly review pack". Every Monday at 8:00 AM, open the work board
and company brief. Produce a one-page summary: what completed last week, what's blocked and why,
what's awaiting my approval (oldest first), and the 3 decisions I most need to make this week.
Post it here with links. Change nothing except the board's "updated" dates. If the board
can't be opened, report that instead.
```

## Confirm and test
1. Open the routine (click the Bot's name → **Details** → Routines) and check:
   - **When to run** shows the schedule you meant, in words, in the right time zone
   - **Instruction** has the right sources, owner, output, and boundary
2. Press **Test**. It does **real work** through connected tools, so make sure write actions are behind approval.
   A new routine does **not** run when it's created; it waits for its next scheduled time.
3. Review the test run:
   - Did it pick up current inputs?
   - Does the output meet the format?
   - Does every action have a source or audit trail?
   - Did it stop at the approval point?
   - Are failures stated plainly?
4. Check **Usage & Billing** after the first few runs.

## Later: schedule a specific approved workflow
- Research prep: "every Thursday, gather {{topic}} sources for next week's article"
- Weekly delivery pack for {{client}}
- Monthly expense summary from the records I provide in {{folder}}

Tie each routine to a result you can see. Check its run history whenever a source or process changes.
Limits: 50 routines per Bot, schedules at least 5 minutes apart. Each run spends usage.
