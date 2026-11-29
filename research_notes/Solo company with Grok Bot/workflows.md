# Running a One-Person Company with Grok Bot: Workflows and Operating Practices

Research date: 2026-11-29. Official docs pages at docs.x.ai/grok-bot/* carry no visible publish date; they were fetched live (maxAge 0) on 2026-11-29 and should be cited as "accessed 2026-11-29". Grok Bot launched in beta on Aug 11, 2026 ([xAI, Introducing Grok Bot, Aug 11 2026](https://x.ai/news/introducing-grok-bot)). Each section below keeps **Official** (xAI docs, x.ai guides and news, and "From Grok Bot Team" templates) apart from **Community** (X threads, Substack, blogs, and third-party marketplace templates).

---

## 1. What do the official use-case, starter-prompt, and how-it-works pages recommend?

### Takeaway
The official docs lay out a three-stage path: (1) connect apps and use one Bot as an assistant, (2) give each repeated task its own Bot with one job, (3) put several one-job Bots on a team toward a bigger goal. Every starter prompt ends with an explicit stop such as "don't send / don't publish / don't pay / don't contact". The primary Bot is the main point of contact and coordinator. A workflow is first made reliable once, then saved as a skill, and only after that scheduled as a routine.

### Cited Findings

**The three-stage path (Official)**
- The use-cases page "build[s] in three steps": first an assistant that "finds information and drafts work in your apps"; then a Bot with a job that "takes over a task you keep repeating"; then a team of Bots that "works together toward a bigger goal". — [docs.x.ai/grok-bot/use-cases (accessed 2026-11-29)](https://docs.x.ai/grok-bot/use-cases.md)
- The same page says: "Every example stops for your review. Keep sending, publishing, purchasing, and production changes behind approval." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- On splitting work: "Watch for the asks you make every week, like qualifying inbound leads or matching invoices. Give each one to a Bot with that single job, so it builds up the context to do it well." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- Once a Bot does a job well, the page gives three steps: "Tell the Bot its job and its limits in chat, and ask it to remember them"; "Save the steps as a skill, then create a routine to run it on a schedule"; "Save test logins in Vault or enter them in a Secure Form, never in chat." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)

**Connected-app examples relevant to a solo operator (Official, quoted)**
- Gmail: "Wake up to a sorted inbox. Sorts the night's mail before you're up, drafts replies to the threads that need you, and leaves every draft for you to send." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- Google Calendar: "Every Sunday evening, reads the week ahead, flags clashes and packed days, and sends you a short plan for Monday." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- Google Drive: "Reads the briefs and past decks in a folder, drafts the next one in your format, and leaves it in Drive for your edits." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- Notion: "Every Friday, drafts a progress update for each project page, highlights what changed, and adds it once you approve." Granola: "Each evening, reads the day's Granola notes, pulls out every action item with its owner, and drafts a post... that goes out once you approve." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)

**Starter prompts, quoted verbatim (Official), grouped by solo-business function**
- *Daily ops / morning brief:* "Sum up what changed since yesterday in my inbox, calendar, Slack, and docs, and flag what needs me. Draft it as a post for #team; don't send it." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Inbox:* "Sort my unread email into urgent, needs a reply, and FYI. Draft replies to the urgent ones and don't send anything." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Research / competitive intel:* "Check these three competitors for anything they launched or repriced this week. Send me a short list with links and what it means for our messaging." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Scheduling / travel:* "Find flights to Austin for Thursday, back Sunday, with no red-eyes, and a hotel near downtown. Send me the two best options; don't book anything." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Sales call prep:* "Prep me for my 2 PM: who is attending, what we last discussed, and any open threads. Keep it to one page." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Sales outreach / lead qualification:* "Qualify this morning's inbound leads against our ideal customer profile. Draft intro replies with times I'm free for good fits and a polite no for the rest; don't send anything." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Bookkeeping / invoices:* "Match this week's invoices in the finance inbox to their purchase orders. List the ones that don't match and draft a note to each owner; don't approve or pay anything." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Expenses:* "Build this week's expense summary, match receipts from the finance inbox, and flag policy exceptions. Draft one follow-up per owner; don't send them." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Content drafting:* "Pull what we shipped this week from the changelog and Slack, and draft the newsletter and three posts in our voice. Bring me the drafts; don't publish anything." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Paid media:* "Compare this month's spend by campaign with our budget and target CAC, and recommend where to move money. Don't change any budgets." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Customer / account health:* "Rank the accounts in my book by churn risk and expansion potential from usage, tickets, and renewal dates. Suggest a next step for each; don't contact anyone." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Product support / bug repro (for SaaS or digital product sellers):* "Reproduce this bug in staging with a fresh test account. Send me the exact steps, screenshots, and browser details; don't use customer data." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Other listed one-job Bots:* Talent scout ("Find 20 candidates... Draft outreach in my voice; don't contact anyone") and Product performance ("...don't change production settings"). — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)

**"Build a team of Bots for a bigger goal" (Official)**
- "Some goals take more than one job, like a launch campaign or the month-end close. Ask your primary Bot to set up a few Bots that each own one part. They pass the work along, and you check the result. To get help splitting the work into jobs, start from dr eggbot." — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- **Campaign team** (launch prep), "Runs Mondays at 9 AM": 1. Sign-ups, which "pulls last week's sign-ups by channel"; 2. Launch drafts, which "drafts a launch note and three posts from the numbers"; 3. Fact check, which "checks the drafts against the numbers and brand doc". — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- **Month-end close** (bookkeeping), "Runs on the 1st of each month": 1. Invoices, which "matches invoices in the finance inbox to purchase orders"; 2. Expenses, which "reconciles expense reports with receipts"; 3. Exceptions, which "lists every mismatch for your sign-off". — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- **Support queue** (customer support), "Runs weekdays at 9 AM": 1. Ticket triage, which "sorts new tickets and drafts replies"; 2. Bug repro, which "reproduces bug reports in staging with a test account"; 3. Help pages, which "flags help pages that need fixing". — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- Each official team follows the same shape: gather or produce, then draft, then an independent check or exceptions stage that ends in human sign-off. — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)

**How Grok Bot works: primary Bot vs one-job Bots, memory vs source of truth (Official)**
- The page walks one request end to end ("Sign me up for the same conference as last year and expense it"): memory, then Gmail, then computer/Secure Form/Vault, then Auto Review asks before emailing finance, then the expense is logged to a Google Drive Finance sheet. — [How Grok Bot Works (accessed 2026-11-29)](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- "Most Bots work best with one clear job, like your expenses Bot. Your primary Bot is different. It's your main point of contact. It checks in with you on its own and coordinates your other Bots." — [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- "Start new work with your primary Bot. When the same kind of request keeps coming back with its own sources, rules, or schedule, give it its own Bot, or ask your primary Bot to create one. A Bot with one job builds up memory for that job, so you only explain it once." — [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- Best practices include: "Give work its own Bot when it has its own sources, schedule, or approval needs"; "Ask a Bot to remember rules that last. Put the details of a single task in your message"; "For numbers that change, like prices or budgets, ask the Bot to look them up instead of relying on memory"; "Get a task working once and save it as a skill. Then create a routine..."; "Add specific Ask first rules for sending, publishing, and deleting"; "Treat anything on the computer as available to all your Bots"; "In a group chat, make one Bot responsible for each step." — [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- Memory is per Bot. A few facts (name, time zone) are shared across all Bots. Each Bot keeps "your preferences, the rules you ask it to follow, and a dated log of its work". — [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- The Bots page has a section titled "Memory is not a source of truth": "Keep changing facts in the source system. Ask the Bot to cite or reopen current data for consequential decisions... Back safety boundaries with approvals and Auto-review rules rather than memory alone." — [Create and manage Bots (accessed 2026-11-29)](https://docs.x.ai/grok-bot/bots.md)
- When creating a Bot: "In your first message, give the Bot its job, sources, and approval boundaries, and ask it to remember them. Send a real first task with a clear finish line." — [Create and manage Bots](https://docs.x.ai/grok-bot/bots.md)
- Lasting rule vs task, as the docs phrase it: "Lasting rule: 'From now on, never send external messages without approval.'" vs "Task: 'Draft follow-ups for these twelve accounts.'" — [Create and manage Bots](https://docs.x.ai/grok-bot/bots.md)
- Roster organization: pin active Bots; "Group Bots by project, client, or business with sections"; "Hide from sidebar" keeps routines running; on iPhone, "Duplicate a Bot to reuse a role for a different scope" (copies profile, skills, and routines, but not memory). — [Create and manage Bots](https://docs.x.ai/grok-bot/bots.md)

**Handoffs and group chats (Official)**
- Bot-to-Bot handoff is "useful when: One Bot owns a source system and another owns the deliverable; A specialist should review a draft; A blocker belongs to another role; A long-running job should continue without you coordinating every step." Also: "Ask for a single owner at each stage. Parallel handoffs create duplicate work and noisy updates." — [Message and collaborate (accessed 2026-11-29)](https://docs.x.ai/grok-bot/chat-and-collaboration.md)
- Suggested group kickoff, quoted: "@Researcher gather the source material and link every claim. @Writer turn the findings into a launch draft. @Reviewer check the draft against the sources and list only blocking issues. Do not publish anything." — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration.md)
- Group limits: 2 to 6 Bots per group. "Approval requests, secret and login requests, and email or Slack drafts do not appear in a group." "Bot-to-group handoff messages are text-only." — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration.md)
- Usage note: "Every Bot reply counts toward your usage, including replies in a group and messages between Bots, so fewer Bots in a group means fewer replies." — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration.md)
- Conversation hygiene: "Lead with the result you need... Link the source of truth. State what the Bot may change and what requires approval. Ask for evidence—links, screenshots, or a short action log." — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration.md)

**Official guide and launch post**
- Grok Bot 101 (Matt Palmer, Sep 11, 2026) gives three ways to work with a Bot: chat, routines/triggers, and other Bots. "I treat bots as specialists. Because they can talk to each other, one specialist can ask another for help." Its example: a Marketplace bot that "when it needs a judgment call... can ask my Chief of Staff bot." — [Grok Bot 101, x.ai, Sep 11 2026](https://x.ai/bot/guides/grok-bot-101)
- Grok Bot 101 heuristic: "Anything I would do by hand on LinkedIn or X, I give to a bot. Anything I would feel bad about asking an intern to do, I give to a bot." It also gives an example of a personal CRM in Notion built from X follows "using only public profile information." — [Grok Bot 101](https://x.ai/bot/guides/grok-bot-101)
- The launch post describes the internal pattern: "A chief of staff sits on top, with a specialist for each lane: inbox management, expenses, recruiting, bug fixes, or operations." — [Introducing Grok Bot, Aug 11 2026](https://x.ai/news/introducing-grok-bot)

### Inferences
- A solo founder can map the official material onto their own functions: inbox (Gmail sorter), scheduling (Calendar weekly plan, travel coordinator), research (competitive intelligence), sales (sales development, meeting prep, account health), bookkeeping (invoice coordinator, expense manager, month-end close team), content (content marketer, campaign team), support (support queue team), and client reporting (Notion Friday update). Client delivery is the one function with no dedicated official starter prompt. It has to be pieced together from the Drive "draft in your format" example and the community guidance in section 3.
- The official "team" examples always end in a verification or exceptions Bot. That supports treating an independent "check" stage as a default for any multi-Bot workflow.

### Gaps
- None of the docs pages show a published or updated date. Wording may change. The Bots page itself says Personal Bots "no longer have a description or a Bot settings page", which shows the UI has already changed since earlier guides (see section 3).
- There is no official starter prompt specifically for client delivery, invoicing customers (accounts receivable), or customer-facing proposal writing.

---

## 2. Which official Bot templates in the gallery suit solo businesses?

### Takeaway
The gallery (x.ai/bot/marketplace, reached in-app via Connect apps → Bot templates) listed 35 Bots on 2026-11-29. Only a few are labelled "From Grok Bot Team". Most templates are written by individual creators, some of whom appear to be xAI/Cursor staff. The ones most useful to a solo business are dr eggbot (sets up a roster), Outbound Prospecting, SEO & AEO Desk, Haggle Bot (cutting SaaS spend), GTM Loop Closer, Copy Humanizer, Researchy, Clip Bot or Stills & Clips Desk (creators), Executive Assistant, Event Request Desk, and Alfred (roster governance). Nearly all of their descriptions include a "never sends without you" boundary.

### Cited Findings
- How to reach the gallery: "open **Connect apps** in the sidebar and choose **Bot templates**. The gallery opens on x.ai in your browser. Open a template link and choose **Import Bot**." Shared templates "are created by other users, not by Grok Bot", and adding one accepts third-party bot terms. — [Create and manage Bots](https://docs.x.ai/grok-bot/bots.md)
- Marketplace categories: From Grok Bot Team, Engineering, Sales, Marketing, Design, Personal, Recruiting & People, Product, Operations. The listing had 35 Bots when observed on 2026-11-29. — [x.ai Bot Marketplace, via x-ai provider listing (observed 2026-11-29)](https://x.ai/bot/marketplace)
- **Labelled "From Grok Bot Team"** (closest to official):
  - *Outbound Prospecting* (Krista Letz; also in Sales): "Finds prospects that match your ideal customer, then drafts a first message to each one. Every name is researched on the public web, and nothing sends without your yes." — [Marketplace: Outbound Prospecting](https://x.ai/bot/marketplace/bots/pg)
  - *SEO & AEO Desk* (Adam Tanguay; also in Marketing): "Turns your keywords into content ideas and writer-ready briefs for search and AI answers. Works from a pasted keyword list or your Search Console." — [Marketplace: SEO & AEO Desk](https://x.ai/bot/marketplace/bots/seo-aeo-desk)
  - *Haggle Bot* (Daniel Gartshein): "Inventories your SaaS spend from Ramp and bills, finds evidence-backed savings... and drafts vendor counters for your review. Never spends, signs, or sends without you." — [Marketplace: Haggle Bot](https://x.ai/bot/marketplace/bots/haggle-bot)
  - *Recruiting Coordinator* (Tommy Hansen): it schedules interview loops and "never emails a candidate without you". This is less relevant to a true solo founder. — [Marketplace: Recruiting Coordinator](https://x.ai/bot/marketplace/bots/mr-toms)
- **Featured, and cited in the official docs:**
  - *dr eggbot* (Lauren Tan): "Asks you a few questions, then sets up the Bots for you, one job each." The docs recommend it to "set up several Bots at once". — [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md); [Marketplace: dr eggbot](https://x.ai/bot/marketplace/bots/dr-eggbot-v2)
  - *tinkabot* (Lauren Tan): "Wraps an API in a plugin made of an MCP server and skills, tests it, and publishes it only when you say so." This matters for solo businesses whose tools have no connector. — [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
  - Other Featured templates whose descriptions were not returned: Overheard (Lenny Rachitsky), Tradbot (Claire Vo), Projects Manager (Eric Zakariasson). — [Marketplace listing](https://x.ai/bot/marketplace)
- **Other gallery templates that fit solo businesses** (third-party authors):
  - Sales: *GTM Loop Closer* finds "promises, follow-ups, and customer details left behind in meetings, email, Slack, CRM, or task tools... prepares the reply, task, or update needed to close each loop". *Sales Call Coach* scores calls from a transcript. *Meeting Recap Deck* builds a recap deck "in your slide template... never invents a quote". — [Marketplace listing](https://x.ai/bot/marketplace)
  - Marketing and creator: *Copy Humanizer* "keeps your voice, shows every change and why, and never invents a fact". *Clip Bot* "finds the best moments in a long recording and cuts them into short captioned clips". *Stills & Clips Desk* (Matt Palmer) pulls "stills, thumbnails, and short clips out of your footage" and writes captions and alt text. — [Marketplace listing](https://x.ai/bot/marketplace)
  - Research: *Researchy* (Farzad) is "A research and fact-check desk that runs every pass on the latest Grok model with live web search. For anyone who needs sourced, dated claims." — [Marketplace: Researchy](https://x.ai/bot/marketplace/bots/researchy)
  - Operations: *Executive Assistant* (Natasha Kuo) does exec support, "sheet↔calendar checks". *Event Request Desk* "scores every event, sponsorship, and speaking ask, then drafts your yes or no... never sends without you". *Office Ops Desk* writes digests. — [Marketplace listing](https://x.ai/bot/marketplace)
  - Product and QA (SaaS or digital product sellers): *Startup QA Bot* "walks your product every weekday in its own test account... never touches real data". *PM bot* writes "the dated cut... Engineering doesn't start until you approve it". *QA bot* "runs the acceptance checklist and says pass or fail before you ship". — [Marketplace listing](https://x.ai/bot/marketplace)
  - Design: *Critiquito* (design critique, "never edits your files") and *Imogen* (alt text). — [Marketplace listing](https://x.ai/bot/marketplace)
- **Alfred** (Robin Delta, Operations; a community template, not labelled From Grok Bot Team) "designs, audits, and governs your Grok Bot organization... Recommends the smallest useful structure, defaults new bots to zero, and never creates or changes anything without your exact yes." Its published operating instructions say:
  - Humans keep "strategy, hiring/firing, legal, finance, pricing, commercial commitments, sensitive people decisions, major customer commitments, production changes, final approval, and company outcomes." Bots "prepare, coordinate, monitor, research, draft, analyze, and recommend. They are never the final accountable executive."
  - It gives a ladder of the "smallest sufficient intervention". The ladder runs from "no change" and "stop low-value work" through "deterministic automation", "add a Skill", and "add a Routine to a proven workflow" up to "create one focused Bot" and finally "add Specialist Bots only when necessary".
  - "A different schedule, format, tool, department, prompt, or audience does not justify another Bot. Prefer a Skill when the parent Bot already owns the outcome. A Routine is eligible only after the manual workflow already worked, the trigger is stable, sources are reliable, a human owner exists, missing/stale/retry/duplicate/approval behavior is defined, and a safe test succeeded."
  - Map each automation candidate as: "trigger → inputs → steps → decisions → human owner → handoffs → output → recipient → completion evidence → exceptions → failure consequences."
  — [Marketplace: Alfred (accessed 2026-11-29)](https://x.ai/bot/marketplace/bots/alfred)
- Nate B. Jones offers his own paywalled starter Bots, "Super Doer Bot" and "Business in a Box Bot". The second "takes a business idea and builds the motions around it". These are community templates distributed to his subscribers, not part of the gallery. — [Nate's Substack, Aug 14 2026](https://natesnewsletter.substack.com/p/grok-bot-review)

### Inferences
- A suggested starter roster for a solo seller built from gallery parts: dr eggbot or Alfred to design the roster, Outbound Prospecting plus GTM Loop Closer for sales, SEO & AEO Desk, Copy Humanizer, and Clip Bot for content, Researchy for evidence, Haggle Bot for cost control, and Startup QA Bot for SaaS sellers. Alfred's "default to zero new Bots" stance pushes against importing many templates. A solo founder should import only the ones that match a recurring job they already do.
- dr eggbot and Alfred approach roster design in opposite ways. dr eggbot sets up "one job each". Alfred defaults to adding no new Bots and prefers a skill over a new Bot. The writer could present this as an open design tension.

### Gaps
- The x-ai provider listing returned no descriptions for the Featured Bots Overheard, Tradbot, and Projects Manager, or for dr eggbot's internal instructions.
- There is no bookkeeping, invoicing, or customer-support template in the gallery aimed at a solo seller, apart from Haggle Bot (spend) and the Office Ops Desk digests. The official Expense manager and Invoice coordinator exist only as starter prompts, not as templates.
- The gallery's contents change over time. The listing reflects what was observed on 2026-11-29.

---

## 3. What patterns do practitioner guides recommend? (Community)

### Takeaway
Practitioners agree on a small set of patterns:
- one central "Operator" or "Chief of Staff" Bot, with specialists (Researcher, Delivery, CFO, CMO, Designer) added one at a time;
- a company brief as the source of truth plus a work board with statuses;
- an acceptance check on every task;
- Auto Review "Ask first" rules for external actions;
- handoffs with a single owner per stage;
- skills saved before routines, with a test run on fresh input;
- a weekly review loop where the founder corrects the Bots and the corrections are written back into memory or the skill.

### Cited Findings

**@beamnxw, "Grok Bot Engineering: Set Up a Harness for Your One-Person Company" (X thread, Oct 5, 2026; about 1,048 likes, 159 reposts, 128 replies)** — [X @beamnxw, Oct 5 2026](https://x.com/beamnxw/status/2107143806546002398)
- Framing: "A one-person company needs a way to move work forward while its owner is busy delivering, selling, or making decisions... Your harness gives each task an owner, current context, a reviewable result, and a clear approval boundary." It is written for "a solo business selling a digital product or a service."
- Step 1, Operator: "Create an Operator with a defined job... Use its description for standing rules. Use individual messages for current assignments." The Operator "can start with research, draft preparation, and keeping the work board current. Assign a specific result with every task."
- Step 2, source of truth: "Create a short company brief in your existing notes or documents. Attach it to the Bot or provide an accessible link... Fill unknown fields with unknown. Ask the Bot to identify missing information that blocks its task. Add approved examples of your work." For a creator, "include published articles and accepted edits". For a service business, "include a real delivery example and the agreed scope of work."
- Work board statuses: "ready, working, blocked, awaiting approval, complete". "Use the brief for stable business context. Use the board for current progress. Keep changing facts linked to their source and update date... For consequential decisions, ask it to reopen the current source."
- Step 3, access: "start with your offer document, approved examples, and public research sources." For logins, "open Agent Computer, take control, complete the login, and return control." "All Bots on your account share their cloud computer... Review connected accounts when you add a new role." Then "Open Settings → General → Auto-review... add Ask first rules for the external actions listed in your company brief. Ask first takes priority when approval rules overlap."
- Step 4, acceptance check: "A task should describe what finished work looks like." Example criteria for a small product launch: "The offer, price, and terms match the source document. Each factual claim has appropriate supporting evidence. The writing follows your approved examples. The final document is accessible from the conversation. The board identifies the next decision you need to make." For client delivery, the check "might be agreed scope and required files". For expense preparation, it "might be source receipts and totals that reconcile with the records."
- Step 5, handoffs: "Start with the Operator owning the complete task. Add a specialist when there is a recurring job worth separating. A Researcher could own evidence gathering. A Delivery Bot could own preparing the customer artifact. The Operator keeps the board and your review queue current." Also: "Keep one owner for each stage. Ask the receiving Bot to inspect the saved work before continuing... For an uncertain external action, inspect its destination and action record before attempting it again."
- Step 6, skills: "Run a small real task and correct its output" before saving it as a skill. "Try the method on another input before scheduling it. Check how it handles a missing source or incomplete brief."
- Step 7, routines: "Set the time zone... Check Usage & Billing as you begin recurring runs... Confirm the schedule, source documents, owning Bot, and expected output... Use Test run... Test runs perform real work." Later candidates: "research preparation, a weekly delivery pack or an expense summary from the records you provide. Keep each routine tied to an observable result." After a deliverable is accepted: "save the final version, update the board, and record the correction you want reused. Update the skill when that correction changes the process."
- The thread's copy-paste blocks (the Operator description, company brief fields, work-board fields, launch-task prompt, handoff template, skill-save prompt, and routine prompt) did not come through in the scrape. They were probably images or embedded blocks.

**Justin Butlion, "How I use Grok Bot as a solopreneur: 8 agents running 11 routines using 15+ tools" (Substack, Oct 2, 2026; partly paywalled)** — [Coffee + Revelation, Oct 2 2026](https://justinbutlion.substack.com/p/how-to-use-grok-bot-solopreneur-guide-examples)
- He set up a "Chief of staff" first. Its duties: "Delegate tasks I assign it to the most relevant agent. Share any rules I setup to the other agents. Enforce those rules. Act as a central point for the flow of information. Share with me my daily and weekly reports. Set up new agents."
- Naming: Bots are named by role, which "lowers the mental energy needed to work with the 'team'."
- His three reasons for one agent per role:
  - parallel execution: "an agent performs tasks sequentially... agents can work in parallel";
  - avoiding "context window contamination and 'prompt drift'";
  - keeping routines organized ("Having all your recurring tasks under a single agent makes it difficult to troubleshoot failures").
- "Add one agent at a time and structure your team in a clear hierarchy." His order: Chief of Staff, then CMO and CFO (the CFO uses Mercury's MCP server), then designer, analyst, support, email specialist, and product manager. His first tools were Buffer, Mercury, Asana, Slite, Google Calendar, Google Drive, and X.
- Exclusive ownership rules: "Designer is the only agent that is allowed to create new images." "CFO and Chief of Staff are the only agents allowed to use the Stripe connectors."
- Weekly review pack: one group chat, "Weekly Report Review" (Chief of Staff, CMO, CFO, analyst). Each Monday the Chief of Staff shares a report covering productivity, finances, cash flow, loan payments, SaaS user activity, and social output. "The analyst is responsible for putting the report together... and the Chief of Staff is responsible for reviewing it." He uses the review to correct the agents. For example, the CFO had treated some Mercury expenses as personal, so he told it "all expenses should be considered business expenses."
- "Company brain": he connects Slite (or Notion or Confluence) so agents can write "strategies, best practices, SOPs, and research findings". He keeps "Support FAQs" for the support agent and documents KPIs so agents "can see if the weekly report numbers are positive or negative."
- Cost: his "$60 a month subscription has covered all my needs" (his own experience).

**Kevin Fernando, "What Is Grok Bot? How I Built an AI Team That Does Real Work" (solopreneurtools.io, Nov 17, 2026; video recorded Oct 26, 2026; pricing checked Nov 12, 2026)** — [Solopreneur, Nov 17 2026](https://solopreneurtools.io/online-business-tools/what-is-grok-bot)
- Six jobs for solo businesses:
  1. a Friday client update taught by demonstration;
  2. first-draft email replies that ask for missing scope rather than promising (the reply "left a delivery date open until we actually know the scope");
  3. watching a company or site for changes that matter ("keep the watch list focused. Otherwise you have built yourself an AI that is really good at sending you more notifications");
  4. finding patterns in customer feedback ("keep the original sources");
  5. catching outdated website details before they go live ("have it show you the change before anything goes live");
  6. a small team of Bots on one project. One Bot collects approved event information, a second drafts the homepage update and announcement, and a third checks that everything matches. The checker "flags it for me instead of making something up" (a missing registration link).
- Testing skills: "test it with a completely different week. If it gives you back last week's answer, it has not actually learned the job." Also: "The skill tells Grok what to do. The routine tells it when to do it."
- Hiring analogy: "You probably would not hire 10 people at once... Pick one job in your business that you want off your plate and build that bot first... Do not start by trying to automate your entire business."
- Pricing as of Nov 12, 2026: Premium $30/mo, Super $100/mo (3.5x Premium usage), Ultra $200/mo (12x), all with weekly limits. Plus ($8) and Free do not include Grok Bot.

**Nate B. Jones, "Grok Bot Review: Is the $200 AI Agent Team Worth It?" (Substack, Aug 14, 2026; mostly paywalled)** — [Nate's Substack, Aug 14 2026](https://natesnewsletter.substack.com/p/grok-bot-review)
- Value bar: "Did my agent tell me what to do, or did it hand me the finished thing? Told is last year. Done is the frontier."
- He built "twelve working Bots" in "roughly eight hours", including a Chief of Staff, a landing-page lead, and a research specialist for customer language.
- The shared computer is the point: "one Bot can research something, save it, and message another without making me download the file... I stopped being the integration layer between two AI chats." He also calls it "the security boundary."
- Roster rule (heading only; the detail is paywalled): "a Bot owns a theme, not a task."

**Other (Official guide, but a practitioner voice)**
- Matt Palmer's "outer loop" pattern: one agent gathers context and hands a "clean prompt" to an executor, which keeps "dirty context out of the 'inner loop' executors." — [Grok Bot 101, Sep 11 2026](https://x.ai/bot/guides/grok-bot-101)

**Conflicts and changes between sources**
- *Where standing rules live.* @beamnxw (Oct 5, 2026) says to put standing rules in the Bot's description via Edit Profile, and Grok Bot 101 (Sep 11, 2026) describes Name/Title/Description fields. The current Bots doc says "Personal Bots no longer have a description or a Bot settings page; to change what a Bot does, tell it in chat" (Team Bots still have a description). So the description-based harness step is out of date for personal Bots. Standing rules now go into memory via chat. — [@beamnxw](https://x.com/beamnxw/status/2107143806546002398); [Grok Bot 101](https://x.ai/bot/guides/grok-bot-101); [Create and manage Bots](https://docs.x.ai/grok-bot/bots.md)
- *Billing.* The launch post (Aug 11, 2026) said Grok Bot "comes with its own usage, separate from your Grok and Cursor plans". Current docs say usage "draws from the weekly shared pool across Grok, Grok Bot, and Cursor" under The X Subscription (Premium, Super, Ultra; not Plus). — [Introducing Grok Bot](https://x.ai/news/introducing-grok-bot); [Grok Bot on The X Subscription](https://docs.x.ai/grok-bot.md)
- *Isolation.* Kevin Fernando notes that the marketing page "today also says every bot has its own computer". The docs say "All of your Bots share one cloud computer assigned to your user account" and "Do not use separate Bots as a security boundary." — [Solopreneur](https://solopreneurtools.io/online-business-tools/what-is-grok-bot); [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)

### Inferences
- The community patterns converge on a four-Bot harness for a one-person company:
  - **Primary/Operator**: owns intake, the work board, the review queue, and rule enforcement. This is the official "primary Bot".
  - **Researcher**: evidence with links and dates.
  - **Delivery**: the customer artifact, checked against scope and required files.
  - An optional **finance/CFO** Bot: expenses, reconciliation, and the weekly numbers.
  The official "Campaign team / Month-end close / Support queue" examples act as specialist sub-teams the Operator can call on.
- The weekly review pack (Butlion) and the "record the correction you want reused" step (@beamnxw) describe the same improvement loop: review output → correct in chat or group → the correction lands in Bot memory or in the skill.
- Butlion's exclusive tool ownership (only CFO touches Stripe) is a useful habit for discipline and audit, but it is not a security control. The docs say every Bot shares the same computer, sign-ins, and Vault card.

### Gaps
- The @beamnxw thread's copy-paste templates (company brief fields, board fields, handoff template, routine prompt) could not be retrieved as text.
- Paywalled sections went unread: Butlion's tool list, task examples, and weekly review process; Nate's "theme, not a task" rule and his starter Bots.
- Not fetched: Reddit threads (r/GrokBot "game changer for my small business"; Butlion's cross-post), because the scraper does not support Reddit. Also not fetched: the Facebook post about a "paper that takes apart one company run entirely by Grok bots" (title "Harness Engineering for Grok Bot: Anatomy of a Self-Running Bot Team"), Chuck Russell's Medium post, and YouTube walkthroughs. Kevin Fernando's video is summarized only through his written post.
- No practitioner source with hard outcome data (hours saved, revenue impact) was found. Claims are anecdotal.

---

## 4. What should NOT be delegated, and where must the human stay in the loop?

### Takeaway
Official guidance keeps these behind explicit approval: sending messages, publishing, purchases and transfers, deleting or overwriting data, changing permissions, production changes, and accepting legal terms. Bots should draft, reconcile, and recommend first. Community templates such as Alfred go further. They keep strategy, pricing, legal, finance, commercial commitments, and final accountability with the human. Separate Bots are not a security boundary, so client isolation needs care.

### Cited Findings
- "Prefer explicit boundaries for: Sending messages or invitations; Publishing content; Purchases and financial transfers; Deleting or overwriting data; Changing permissions; Production changes; Accepting legal terms." Also: "An approval controls the proposed action. It does not reverse work already completed." — [Approvals, security, and privacy (accessed 2026-11-29)](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Example boundary prompt: "Reconcile the campaign data and draft a recommended budget change. Do not change the campaign or message the agency. Ask for approval after showing the current value, proposed value, and expected impact." — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- How Auto Review works:
  - It is on by default and model-based. "Ask first rules always stop matching actions... If both kinds of rule match, Ask first wins."
  - Limits are 20 Allow and 20 Ask-first rules, at most 1,000 characters each.
  - "Write one short, narrow rule for each action", for example "Ask first before sending any external email." Avoid broad rules like "allow everything in the browser."
  - "Auto Review is model-based and should complement, not replace, least privilege and explicit approval boundaries."
  — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Prompt injection: "Only your own messages count as instructions... These checks lower the risk from harmful content, but they don't remove it. Keep Ask first rules on anything you can't undo." — [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- Drafts by default:
  - "Bots draft outgoing messages for your review by default", shown as a draft card marked "Needs approval". The owner can choose "Disable drafts for Bot".
  - "Email from the Bot's own address that you didn't request in chat, such as email from a routine, always waits as a draft."
  - Forwards and emails with attachments Auto Review "can't fully read" always wait for an OK.
  — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration.md); [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Payments: "A card saved in Vault fills in at checkout without a separate approval each time. If you want to approve every payment, don't save the card." Never paste passwords, one-time codes, or API keys into chat. Use Vault, 1Password, a Secure Form, or a secret card. For SSO, passkeys, or CAPTCHAs, the human takes control of the computer. — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md); [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- Shared-computer boundary: "All of your Bots share one cloud computer... Files, browser sessions, and command line credentials on that computer are available across your Bot roster. Do not use separate Bots as a security boundary." When one Bot signs in, "your other Bots are signed in too", and they "can use the work card in Vault." — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md); [How Grok Bot Works](https://docs.x.ai/grok-bot/how-grok-bot-works.md)
- Least privilege: "Connect only the tools a workflow needs. Use scoped service accounts... Start with read-only tasks and draft outputs... Preserve source links and an action log for important decisions." Local computer execution defaults to "Ask every time". The docs advise "Use **Never allow** unless a Bot has a specific reason to work on your local files." — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Sharing templates: "do not put secrets, customer data, or internal URLs in a Bot you share." — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Background approval cards (from routines) "expire after 30 minutes" if unanswered. Cards from chat do not expire. — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- *Community.* Alfred's operating instructions reserve these for humans: "strategy, hiring/firing, legal, finance, pricing, commercial commitments, sensitive people decisions, major customer commitments, production changes, final approval, and company outcomes." Approval "applies only to the exact action, target, scope, version... Do not infer approval from silence, vague agreement, a previous approval." — [Marketplace: Alfred](https://x.ai/bot/marketplace/bots/alfred)
- *Community.* Kevin Fernando: "I would not [let a bot send email or publish on its own], at least not at first." He also warns against connecting "several clients' logins to one shared environment" until isolation is checked. — [Solopreneur, Nov 17 2026](https://solopreneurtools.io/online-business-tools/what-is-grok-bot)
- *Community.* @beamnxw: for consequential decisions, "ask it to reopen the current source". For an uncertain external action, "inspect its destination and action record before attempting it again." — [X @beamnxw, Oct 5 2026](https://x.com/beamnxw/status/2107143806546002398)
- *Counterpoint, Official marketing quote.* A SpaceXSI salesperson says: "I showed Grok Bot a workflow once and now I just fully trust it to run forever... it does it without me verifying and reviewing." This sits uneasily next to the docs' review-first guidance. — [Introducing Grok Bot, Aug 11 2026](https://x.ai/news/introducing-grok-bot)

### Inferences
- For a solo founder, the practical rule set is:
  - Ask-first rules on external email, social publishing, payments and refunds, customer contact, CMS or website publishing, and deletions;
  - no card saved in Vault unless auto-pay is truly intended;
  - a human decides pricing, offer terms, client scope changes, contracts, and tax or legal positions.
- Freelancers who serve several clients from one account cannot rely on separate per-client Bots for confidentiality. Because the computer, sessions, and Vault are shared, they should limit which client logins are connected and clean up files and sessions after each engagement.

### Gaps
- No official guidance specifically on tax filing, legal advice, or regulated financial decisions for small businesses beyond the general approval list.
- It is unclear whether "every bot has its own computer" on current marketing pages means a change from the shared-computer model in the docs. This was not verified on the live marketing page.

---

## 5. How do routines and event triggers enable recurring operations?

### Takeaway
A routine tells one owning Bot when to run a saved skill, either on a schedule or on an event (Slack, GitHub, Linear, Sentry, PagerDuty, email to the Bot's own address, or a webhook). Routines run in the cloud while the laptop is closed. The official sequence is: do the task once, save it as a skill, test it, and only then schedule it. Every routine should name its owner, schedule and time zone, input source, expected result, approval boundary, and what happens when data is missing or stale. Frequent schedules and broad triggers can burn through a week of usage in a day.

### Cited Findings
- Definitions: "A skill is a reusable set of instructions for how to do a task. A routine tells one Bot when to run a workflow: on a schedule, or when something happens, such as a Slack message, a GitHub, Linear, Sentry, or PagerDuty event, an email, or a webhook call. Start with a one-time task. Make it reliable, save the method as a skill, and only then automate it." — [Skills and routines (accessed 2026-11-29)](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- A useful skill states: "1. When to use it 2. Required inputs and access 3. The sequence of work 4. How to validate the result 5. What to return 6. What requires approval." Example save prompt: "Save the process we just used as a skill called 'Weekly account health.' Include the source systems, risk definitions, output format, and the rule that customer contact always requires approval." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Private skills form "one library shared by all your Bots". Skills are invoked by name, and `@` mentions Bots, groups, routines, and apps. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- "Teach a task" (demonstration):
  - It records visible computer interaction "for up to ten minutes" and no microphone audio.
  - "The learned skill is a draft. Add decision rules, failure handling, and approval boundaries."
  - It "may be enabled gradually".
  — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Example routine prompt: "Every weekday at 8:00 AM, run the Daily customer-risk skill against the current account list. Post a linked watch list in this conversation. Do not contact customers. If the source data is unavailable, report the failure instead of using old data." The user should confirm "the owning Bot; the schedule and time zone; the input source; the expected result; the approval boundary; what should happen when a source is missing." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Example event trigger: "When a message in `#customer-escalations` contains a support ticket link and the phrase 'needs repro,' open the ticket, reproduce the issue in staging, and post a repro pack in this conversation. Never post back to Slack without approval." The docs warn: "Avoid broad listeners such as 'every new message.'" Only new activity after the trigger exists counts. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Webhooks: the routine shows a POST URL and a bearer key. "A 200 response means Grok Bot accepted the call and started a run, not that the Bot has finished." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Email triggers can use "an email to your Bot's own address". — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Testing: "A test run performs real work. It can navigate websites, change files, and call connected tools. Use safe inputs and keep write actions behind approval." Review "whether it selected current inputs... whether every action has a source or audit trail; whether it stopped at the intended approval point; whether failure states are explicit." A new routine "waits for its next scheduled time; it doesn't run when it's created." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Limits:
  - Up to 50 routines per Bot, with the 20 most recent run records kept per routine.
  - Schedules must be at least 5 minutes apart.
  - 300 runs per hour across all routines, and 200 per routine. Runs over the limit fail with "Automation run rate limit exceeded" and are not retried automatically.
  - Deleting a Bot removes its routines.
  — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Usage: "An hourly schedule, a short interval, or a Slack trigger on a busy channel can use a week of usage in a day." Grok Bot may pause routines "after a long period away". — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- "Design routines for trust": "Automate preparation before execution. Have the Bot draft, reconcile, or recommend first. Require approval for sending, purchasing, deleting, publishing, or changing production systems. Include a no-data and stale-data policy. Make retries idempotent where possible. Tell the Bot where to report partial completion. Re-test after a website, app, or source format changes." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- *Official cadences in the examples:*
  - Calendar plan every Sunday evening; Notion update every Friday; Granola action items each evening; Gmail sort overnight.
  - Campaign team Mondays at 9 AM; month-end close on the 1st; support queue weekdays at 9 AM.
  — [Use Cases](https://docs.x.ai/grok-bot/use-cases.md)
- *Community cadences:*
  - Butlion: a Monday weekly report pack in a group chat, with 11 routines across 8 agents. — [Coffee + Revelation, Oct 2 2026](https://justinbutlion.substack.com/p/how-to-use-grok-bot-solopreneur-guide-examples)
  - @beamnxw: routines for "research preparation, a weekly delivery pack or an expense summary from the records you provide", each "tied to an observable result", with run history reviewed "when sources or processes change". — [X @beamnxw, Oct 5 2026](https://x.com/beamnxw/status/2107143806546002398)
  - Kevin Fernando: a Friday client update routine run on a skill taught by demonstration. — [Solopreneur, Nov 17 2026](https://solopreneurtools.io/online-business-tools/what-is-grok-bot)
- *Community, stricter view:* Alfred requires that "the manual workflow already worked, the trigger is stable, sources are reliable, a human owner exists, missing/stale/retry/duplicate/approval behavior is defined, and a safe test succeeded" before any routine. Creation and activation each need their own approval. — [Marketplace: Alfred](https://x.ai/bot/marketplace/bots/alfred)
- *Community, unverified:* a YouTube video titled "Everyone Loves Grok Bot. I See a Problem." says in its search snippet that "On November 1st, Elon Musk said Grok Bot's serving costs were unsustainable. Users burned a week's allowance in hours." Only the snippet was seen; neither the claim nor the video date was verified. — [YouTube (snippet only)](https://www.youtube.com/watch?v=nAEncI4DbYc)

### Inferences
- A sensible recurring-operations calendar for a solo business, drawn only from cadences in the sources:
  - daily: overnight inbox triage drafts, a morning brief, and support ticket triage on weekdays;
  - weekly: a Sunday calendar plan, a Monday review pack or campaign drafts, Friday client updates or project-page updates, and a weekly expense summary;
  - monthly: month-end close on the 1st;
  - event-driven: an email to the Bot's address with receipts, a narrow Slack phrase trigger, or a webhook from a store or form.
- Because usage comes from a weekly pool shared with Grok and Cursor, solo founders should favor daily or weekly schedules and narrow triggers over hourly polling.

### Gaps
- No official numbers on usage cost per routine run, so the cost of a given cadence cannot be estimated.
- No first-hand source shows routines wired to e-commerce platforms (Shopify, Gumroad, Stripe webhooks) for digital product sellers. Butlion mentions Stripe and Mercury connectors but gives no routine detail in the free section.
- The status of "Teach a task" (gradual rollout) for any given account is unknown.
