# GrokBotBook — a harness for a one-person company

A ready-to-paste kit for running a solo business with [Grok Bot](https://docs.x.ai/grok-bot/get-started).
Every task gets four things: **an owner, current context, a reviewable result, and a clear approval boundary.**

Based on the "Grok Bot Engineering: Set Up a Harness for Your One-Person Company"
thread by @beamnxw (Oct 5, 2026), checked against the Grok Bot docs as of Nov 2026.
See [What changed since the article](#what-changed-since-the-article). Some steps in the article are out of date.

## The kit

| # | File | Paste it where | When |
|---|------|----------------|------|
| 1 | [`templates/01-operator-setup.md`](templates/01-operator-setup.md) | First message to a new Bot named **Operator** | Once |
| 2 | [`templates/02-company-brief.md`](templates/02-company-brief.md) | Your notes/docs app, then attach or link it to the Bot | Once, then update |
| 3 | [`templates/03-work-board.md`](templates/03-work-board.md) / [`work-board.csv`](templates/work-board.csv) | A doc or spreadsheet the Bot can reach | Kept current by the Operator |
| 4 | [`templates/04-auto-review-rules.md`](templates/04-auto-review-rules.md) | Settings → General → Auto-review → Custom rules | Once, plus each new role |
| 5 | [`templates/05-task-with-acceptance-check.md`](templates/05-task-with-acceptance-check.md) | Operator conversation | Every task |
| 6 | [`templates/06-handoff.md`](templates/06-handoff.md) | Group chat, mentioning the next Bot | Each stage change |
| 7 | [`templates/07-save-skill.md`](templates/07-save-skill.md) | Bot conversation, after a reviewed task | When a method works |
| 8 | [`templates/08-routine-request.md`](templates/08-routine-request.md) | The conversation of the Bot that owns the job | After the skill works on 2+ inputs |
| 9 | [`templates/09-close-out.md`](templates/09-close-out.md) | Operator conversation | After you accept a deliverable |

Replace every `{{...}}` field. Write `unknown` for anything you don't know yet. Don't leave it out.

## The setup, in order

### 1. Create an Operator with a defined job
1. Install Grok Bot from the [official download page](https://docs.x.ai/grok-bot/get-started), check plan requirements, sign in.
2. **New Bot** (`+` at top of sidebar, or `Cmd/Ctrl+N`) → name it **Operator** → **Create**.
3. Send [`01-operator-setup.md`](templates/01-operator-setup.md) as the **first message** and ask the Bot to remember it.
   Personal Bots no longer have a description field, so lasting rules go in chat.
4. Give it a real first task with a clear finish line (step 4).

Lasting rules go in "remember this" messages. Current assignments go in ordinary messages.

### 2. Give the company a source of truth
- **Brief** ([`02`](templates/02-company-brief.md)) holds stable business context: offer, price, terms, voice, approved examples, external actions that need approval.
- **Board** ([`03`](templates/03-work-board.md)) holds current progress. Statuses: `ready`, `working`, `blocked`, `awaiting approval`, `complete`.
- Link each changing fact to its source and the date it was last updated.
- Memory is **not** a source of truth. For consequential decisions, tell the Bot to reopen the current source.
- Logins, cards, addresses and phone numbers go in **Vault**, not memory or the brief.

### 3. Connect access around the first workflow
- Start small: offer doc, approved examples, public research sources.
- Add apps (notes, docs, sheets) from **Connect apps** in the sidebar, only when the Bot needs to save work there.
- For sites that need a login: open the Bot's computer, take control, sign in, hand control back. Or save the login in Vault.
- **All your Bots share one cloud computer.** Its files and browser sessions are visible to every Bot. Review connected accounts whenever you add a role.
- Turn on **Auto-review** and add **Ask first** rules ([`04`](templates/04-auto-review-rules.md)). Ask first beats Allow automatically when they conflict. Auto-review is model-based, so also scope each app's access narrowly.
- Local machine access: **Settings → Computer → Your computer → Execution on this computer**. Use **Never allow** unless a task needs your local files.

### 4. Give each task an acceptance check
Use [`05`](templates/05-task-with-acceptance-check.md). It includes acceptance checks for a product launch, client delivery, and expense prep. Swap in criteria that fit your task.

### 5. Make handoffs carry the work
- Start with the Operator owning the whole task. Add a specialist (Researcher, Delivery Bot) only for a **recurring** job.
- Use a group chat when several Bots share one outcome, and mention the Bot that owns the next step.
- One owner per stage. The receiving Bot inspects saved work before it continues ([`06`](templates/06-handoff.md)).
- Before retrying an external action you aren't sure about, check its destination and action record first. It may have already happened.

### 6. Save the process you have reviewed
Run a small real task, correct it, then save it as a skill ([`07`](templates/07-save-skill.md)).
A **skill** is the reusable method. A **routine** schedules or triggers it for one owning Bot.
Before you schedule anything, run the skill on a second input and on a deliberately incomplete brief.

### 7. Schedule work that helps you decide
1. Set the time zone: **Settings → Bot → Timezone**.
2. Watch **Usage & Billing** once routines start. Every run, including **Test**, spends usage.
3. Request the routine ([`08`](templates/08-routine-request.md)), then open it and check **When to run**, the instruction, sources, and owner.
4. Press **Test**. It does **real work** through connected tools, so use safe inputs.
5. Check run history whenever a source or process changes.

After you accept a deliverable, use [`09`](templates/09-close-out.md): save the final version, update the board, record the correction, and update the skill if the correction changes the process.

## What changed since the article

| Article says | Current docs (Nov 2026) |
|---|---|
| New → Create new Bot → **Edit Profile**, put standing rules in the **description** | Personal Bots **no longer have a description** or Bot settings page. Put standing rules in chat and ask the Bot to remember them. Only Team Bots still have a description (under **About**). [Bots](https://docs.x.ai/grok-bot/bots) |
| Use **Marketplace** for plugins | Use **Connect apps** in the sidebar. |
| Reference skills from the **slash menu** | Ask for a skill by name. `@` mentions Bots, groups, routines, and apps. Turn on a private skill per Bot under Connect apps → Private skills. [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations) |
| Time zone in Settings → General → Bot | **Settings → Bot → Timezone** (Auto-detect follows this computer). |
| Use **Test run** | The button is **Test**. A new routine doesn't run when created; it waits for its next scheduled time. |
| Approvals doc at `/approvals-security-and-privacy` | Auto-review details are now on [Grok Bot security](https://docs.x.ai/grok-bot/security#approvals-and-auto-review). The older link is still referenced. |
| (not mentioned) | No memory screen: ask "What do you remember about me?", "Forget that…". Credentials belong in Vault. |
| (not mentioned) | Limits: 50 routines per Bot, schedules ≥ 5 min apart, 300 routine runs/hour total. |
