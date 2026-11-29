# 08 — Request a routine

Set the time zone first: **Settings → General → Timezone** (Auto-detect follows this computer). Then paste this into the conversation of the Bot that should **own** the job.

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
APPROVALS: Don't raise approval requests during the run; they expire after 30 minutes.
  Mark anything that needs my approval "awaiting approval" on the board, say what you'd do, and stop.
IF A SOURCE IS MISSING OR STALE: report the failure and which source failed. Don't use old data.
IF PARTIALLY COMPLETE: say what finished and what didn't, and mark the board.

Show me the routine's owner, schedule, sources, and expected output so I can confirm them.
```

### Example: weekly review pack
```text
Set up a routine called "Weekly review pack". Every Monday at 8:00 AM, open the work board
and company brief. Produce a one-page summary: what completed last week, what's blocked and why,
what's awaiting my approval (oldest first), the 3 decisions I most need to make this week, and
whether every routine ran as scheduled last week (list any failed or missed runs).
Post it here with links. Change nothing except the board's "updated" dates. If the board
can't be opened, report that instead.
```

## Confirm and test
1. Open the routine and check it. Click the Bot's name at the top of the chat to open its details; routines are listed there.
   The docs say the **Details** tab, but check this in your app: personal Bots no longer have a settings page.
   Then check:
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
4. Check **Settings → Usage & billing → Usage limits** after the first few runs. Routines, Test runs, and
   group-chat replies all draw on the same weekly pool as Grok chat and Cursor. Hourly schedules or
   busy Slack triggers "can use a week of usage in a day".

## Later: schedule a specific approved workflow
- Research prep: "every Thursday, gather {{topic}} sources for next week's article"
- Weekly delivery pack for {{client}}
- Monthly expense summary from the records I provide in {{folder}}

Tie each routine to a result you can see. Check its run history whenever a source or process changes.
## Limits and known issues
- 50 routines per Bot; schedules at least 5 minutes apart
- 300 runs/hour across all routines, 200/hour per routine
- Only the 20 most recent run records are kept per routine
- Known bug: runs can fail with `Automation run rate limit exceeded` because of a limit shared across all users,
  even when you're under your own. **Failed runs aren't retried**, so rerun them with **Test**. The weekly pack
  above catches these.
- Email a routine writes waits as a draft until you press Send; there's no unattended sending.
- Grok Bot may pause routines after a long time away. Check for paused routines when you return.
