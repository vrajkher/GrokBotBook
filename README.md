# GrokBotBook — a harness for a one-person company

A ready-to-paste kit for running a solo business with [Grok Bot](https://docs.x.ai/grok-bot/get-started).
Every task gets four things: **an owner, current context, a reviewable result, and a clear approval boundary.**

Based on the "Grok Bot Engineering: Set Up a Harness for Your One-Person Company"
thread by @beamnxw (Oct 5, 2026), checked against the Grok Bot docs as of Nov 2026.
See [What changed since the article](#what-changed-since-the-article). Some steps in the article are out of date.

**Research:** [Solo company with Grok Bot](reports/Solo%20company%20with%20Grok%20Bot.md) (Nov 29, 2026) covers
capabilities, setup, workflows, costs, limits, security, reception, and alternatives. The source notes are in
[`research_notes/`](research_notes/Solo%20company%20with%20Grok%20Bot/). The kit below has been updated to match it.

**The short version:** let Bots prepare everything and execute nothing irreversible. Keep one primary Bot,
add single-job Bots only for recurring work, keep routines draft-only, set a hard spending cap, and don't
save a card in Vault.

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

### 0. Pick a plan and set spending limits first
- **Minimum plan: Premium, $30/month** on The X Subscription (Super $100, Ultra $200). Plus and Free don't include Grok Bot.
  Legacy Cursor plans and linked SuperGrok accounts also work.
- Grok Bot signs in with a **Cursor account**. Unifying Cursor and Grok subscriptions, or linking SuperGrok to Cursor,
  is **permanent**. Decide which account is your main one before you do either.
- Usage comes from **one weekly pool shared with Grok chat and Cursor**. Its size isn't published, and users report it shrank in November.
- Before creating any Bot: **Settings → Usage & billing** → set the **Monthly additional usage limit** (a hard stop; on legacy plans,
  the **On-demand monthly limit**) and leave **Auto top-up off**. Spend alerts don't stop usage.

### 1. Create an Operator with a defined job
1. Install Grok Bot from the [official download page](https://docs.x.ai/grok-bot/get-started) and sign in.
2. Make the Operator your **primary Bot**, the main contact that checks in and coordinates other Bots.
   On **Introducing your primary Bot**, choose **Create primary Bot** and name it **Operator**, or **Choose an existing Bot**.
   Otherwise: **New Bot** (`+` at top of sidebar, or `Cmd/Ctrl+N`) → **Operator** → **Create**, then right-click → **Replace with different Bot** on your current primary.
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
- **All your Bots share one cloud computer**: its files, browser sessions, and Vault are available to every Bot.
  Separate Bots are not a security boundary. Review connected accounts whenever you add a role.
- Freelancers with several clients: keep each client's credentials in a separate Cursor user, not a separate Bot.
- **Keep Auto-review on** (it's on by default; turning it off disables your custom rules) and add **Ask first** rules ([`04`](templates/04-auto-review-rules.md)).
  Ask first beats Allow automatically when they conflict. Auto-review is itself a model and prompt-injection defenses "reduce, but do not eliminate" risk, so also scope each app's access narrowly.
- **Don't save a card in Vault** unless you want purchases to go through without asking each time.
- Local machine access: **Settings → Computer → Your computer → Execution on this computer**. Use **Never allow** unless a task needs your local files.

### 4. Give each task an acceptance check
Use [`05`](templates/05-task-with-acceptance-check.md). It includes acceptance checks for a product launch, client delivery, and expense prep. Swap in criteria that fit your task.

### 5. Make handoffs carry the work
- Start with the Operator owning the whole task. Add a specialist (Researcher, Delivery Bot) only for a **recurring** job.
- Use a group chat (2 to 6 Bots) when several Bots share one outcome, and mention the Bot that owns the next step.
  Approval requests and email or Slack drafts don't appear in group chats, only in one-to-one chats.
- One owner per stage. The receiving Bot inspects saved work before it continues ([`06`](templates/06-handoff.md)).
- Before retrying an external action you aren't sure about, check its destination and action record first. It may have already happened.

### 6. Save the process you have reviewed
Run a small real task, correct it, then save it as a skill ([`07`](templates/07-save-skill.md)).
A **skill** is the reusable method. A **routine** schedules or triggers it for one owning Bot.
Before you schedule anything, run the skill on a second input and on a deliberately incomplete brief.

### 7. Schedule work that helps you decide
1. Set the time zone: **Settings → General → Timezone**.
2. Watch **Settings → Usage & billing → Usage limits** once routines start. Every run, including **Test**, spends usage.
3. Request the routine ([`08`](templates/08-routine-request.md)), then open it and check **When to run**, the instruction, sources, and owner.
4. Press **Test**. It does **real work** through connected tools, so use safe inputs.
5. Check run history whenever a source or process changes.
6. Routines shouldn't raise approval requests: cards from background work **expire after 30 minutes**.
   Have them mark items "awaiting approval" on the board and stop. Routine email always waits as a draft.
7. Limits: 50 routines per Bot, ≥ 5 minutes apart, 300 runs/hour total and 200 per routine. A known bug can fail runs
   with `Automation run rate limit exceeded`, and failed runs aren't retried.

After you accept a deliverable, use [`09`](templates/09-close-out.md): save the final version, update the board, record the correction, and update the skill if the correction changes the process.

## What changed since the article

| Article says | Current docs (Nov 2026) |
|---|---|
| New → Create new Bot → **Edit Profile**, put standing rules in the **description** | Personal Bots **no longer have a description** or Bot settings page. Put standing rules in chat and ask the Bot to remember them. Only Team Bots still have a description (under **About**). [Bots](https://docs.x.ai/grok-bot/bots) |
| Use **Marketplace** for plugins | Use **Connect apps** in the sidebar. |
| Reference skills from the **slash menu** | Ask for a skill by name. `@` mentions Bots, groups, routines, and apps. Turn on a private skill per Bot under Connect apps → Private skills. [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations) |
| Settings → General → Auto-review; Bot time zone | Still correct: Timezone and Auto-review are both under **Settings → General**. [Settings](https://docs.x.ai/grok-bot/settings-and-notifications) |
| Use **Test run** | The button is **Test**. A new routine doesn't run when created; it waits for its next scheduled time. |
| Approvals doc at `/approvals-security-and-privacy` | Still live (updated Nov 23). [Grok Bot security](https://docs.x.ai/grok-bot/security#approvals-and-auto-review) also covers Auto-review. |
| Create an Operator Bot | The app now has a **primary Bot** that checks in and coordinates; make the Operator that Bot. |
| Check plan requirements | Premium ($30/mo) is the minimum. Usage is one weekly pool shared with Grok chat and Cursor; the Aug launch post said it was separate. |
| (not mentioned) | Approval cards from routines expire after 30 minutes (October reports said about 10). |
| (not mentioned) | Teach a task produces a **draft** skill from a recording of up to 10 minutes, and is rolling out gradually. |
| (not mentioned) | No memory screen: ask "What do you remember about me?", "Forget that…". Credentials belong in Vault. |
| (not mentioned) | Limits: 50 routines per Bot, schedules ≥ 5 min apart, 300 runs/hour total, 200 per routine, 20 run records kept. |
