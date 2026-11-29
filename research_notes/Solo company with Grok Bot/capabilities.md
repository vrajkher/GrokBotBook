# Grok Bot product capabilities for a solo founder (as of late November 2026)

Method note: All docs.x.ai pages below were retrieved on 2026-11-29 as markdown (by appending `.md`). Direct fetches from this environment were blocked, so they went through Firecrawl. The docs sitemap gives these last-modified dates: how-grok-bot-works, bots, computer-and-apps, chat-and-collaboration, approvals-security-and-privacy, get-started, faq, mobile, security, settings-and-notifications, troubleshooting, meetings and deployment were updated 2026-11-23. skills-routines-and-automations, vault, initiative, overview, tag-on-x, files-and-results and deep-links were updated 2026-11-19. team-bots was updated 2026-11-16, teams-and-enterprises 2026-11-17, create-a-team-bot 2026-11-13 and use-cases 2026-11-06. ([sitemap](https://docs.x.ai/sitemap.xml)) The rendered Bots page itself also shows "Last updated: November 23, 2026" ([Bots](https://docs.x.ai/grok-bot/bots)). grok.com/help/grok-bot/* pages redirected to the Grok chat home page and could not be read.

## 1. Core building blocks and how they fit together

### Takeaway
Grok Bot is a desktop and mobile app. In it you message named "Bots" (durable AI teammates). They share one persistent cloud computer per user, with a browser, command line and `/workspace` files. They act through connected apps (plugins/MCP), sign in through Vault, 1Password or Secure Forms, and stop for approval through Auto Review. Repeatable work is captured as skills and run by routines. A "primary Bot" is the main point of contact and coordinates single-job Bots. It runs on Cursor accounts and infrastructure.

### Cited Findings
**Overall model**
- The docs call Grok Bot "your AI teammate with a computer." Each Bot works in your apps and on a computer in the cloud, so it keeps working while you're away. Bots can use other services through plugins and custom MCP servers. They can also "hand coding work to Cursor Cloud Agents and attach the results to their reply." — [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works)
- The docs follow one request from start to finish ("Sign me up for the same conference as last year and expense it"). The chain is: Memory (last year's pass and the card rule), then Gmail app (find the receipt), then Computer + Secure Form + Vault (sign in and buy), then Auto Review (ask before emailing finance), then Google Drive (log the expense and report back). — [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works)
- Identity: "A Bot has no account or credentials of its own, so it can't do anything you couldn't, and every action traces back to you." The exception is a team-managed connector using team or service-account credentials. — [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works)
- Grok Bot uses your Cursor account, so there is no separate login. Cursor SSO applies. It needs cloud data storage, and Legacy Privacy Mode is not supported. — [Get started](https://docs.x.ai/grok-bot/get-started); [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy)
- The FAQ says Grok (the SpaceXSI chat app) and Grok Bot are different apps. A "Weekly SuperGrok Limit" in Grok is not about Grok Bot. — [FAQ](https://docs.x.ai/grok-bot/faq)
- There is no model picker. Grok Bot picks a backend model per task, either first-party SpaceXSI or third-party from Cursor's sub-processor list. It does not show which model handled a request, and a team's Cursor model allowlist does not apply. — [FAQ](https://docs.x.ai/grok-bot/faq); [Security](https://docs.x.ai/grok-bot/security)
- Platforms: macOS (Apple silicon and Intel), Windows (x64 and Arm64), Linux (x64 and Arm64; .deb, .rpm, AppImage), iOS 18+ (also iPadOS 18+) and Android 9+. — [FAQ](https://docs.x.ai/grok-bot/faq)
- Other surfaces: X Chat, tagging @bot on X, and Team Bots in Slack and Microsoft Teams. — [FAQ](https://docs.x.ai/grok-bot/faq)

**Bots and the primary Bot**
- "A Bot is a durable AI teammate with a name, a job, its own conversation, and working context that develops over time." You create one with New Bot (+) or Cmd/Ctrl+N. You then give it its job, sources and approval boundaries in the first message and ask it to remember them. — [Bots](https://docs.x.ai/grok-bot/bots)
- Primary Bot: "your main point of contact. It checks in with you on its own and coordinates work with your other Bots." If you don't have one, the app shows "Introducing your primary Bot" with **Create primary Bot** or **Choose an existing Bot**. You can swap it with "Replace with different Bot" (desktop) or "Replace Primary Bot…" (phone). A Team Bot can't be primary. — [Bots](https://docs.x.ai/grok-bot/bots)
- Recommended pattern: start new work with the primary Bot. When a kind of request keeps recurring "with its own sources, rules, or schedule," give it its own Bot. A single-job Bot builds memory for that job. The **dr eggbot** template "asks you a few questions, then sets up the Bots for you, one job each." — [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works)
- Initiative: the primary Bot (marked with a star in the sidebar) offers to take on work it spots and flags app problems, for example when Gmail signs you out. It "offers first" and asks before risky actions. Notifications can be muted per Bot, but turning off the check-ins themselves requires contacting support. — [When your Bot takes initiative](https://docs.x.ai/grok-bot/initiative)
- Roster management: pin Bots, group them into sections (synced between desktop and iOS), and use **Hide from sidebar**, which keeps routines running. **Duplicate** (iPhone) copies the profile, skills, routines and avatar but not history, memory or attachments. Deleting a Bot erases its profile, conversations, memory, routines, attachments and any template shared from it, and can't be undone. Files and sign-ins on the shared computer remain. — [Bots](https://docs.x.ai/grok-bot/bots)

**Memory**
- Each Bot has its own memory: preferences, rules, facts and a dated work log. A few facts about you (name, time zone) are shared by all your Bots. A Bot decides on its own what to save and "doesn't ask first." — [Bots](https://docs.x.ai/grok-bot/bots); [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works)
- There is no memory screen for a personal Bot. You see, correct or remove memories by asking in chat ("What do you remember about me?", "Forget that…"). Resetting a conversation keeps memory. Deleting a Bot deletes its memory. — [Bots](https://docs.x.ai/grok-bot/bots)
- Memory import from another assistant is under Settings → General → Import → Start import. You paste the other assistant's answer, and the result is sent to your primary Bot. — [Bots](https://docs.x.ai/grok-bot/bots)
- Voice chats draw on earlier calls and recent chat. In group chats a Bot can use what you told it privately, and its memory isn't shared with other Bots in the group. — [Bots](https://docs.x.ai/grok-bot/bots)
- Caveat stated in the docs: "Memory is not a source of truth." Ask the Bot to re-check changing numbers such as prices, and keep logins and cards in Vault, not memory. — [Bots](https://docs.x.ai/grok-bot/bots)

**Approvals (Auto Review)**
- Auto Review is on by default and checks each command, app use and computer action. Most actions run on their own. When one needs you, an approval card appears. You can add up to 20 "Ask first" and 20 "Allow automatically" plain-language Custom Rules (max 1,000 characters each), and "Ask first" wins when both match. Card options are Allow once, Always allow (saves a rule) and Deny. — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy)
- Only your own messages count as instructions. Text in emails or web pages doesn't count as your request. The docs add that "These checks lower the risk from harmful content, but they don't remove it." Auto Review is "model-based." — [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works); [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy)
- Approval cards raised by a routine or other background work expire after 30 minutes. Cards from a chat you started wait indefinitely. — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy)
- Drafts: Bots draft outgoing email and Slack messages for review by default. Per Bot, you can choose "Disable drafts for Bot." — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)

**Templates / marketplace**
- You share a Bot as a template via Share → Create a copy → Publish → Copy link. A new template link is public and exposes identity, description, skills and routines. It does not include your computer, logins or history. Recipients choose "Add to Grok Bot," which accepts the third-party bot terms. — [Bots](https://docs.x.ai/grok-bot/bots)
- Templates are browsed via Connect apps → Bot templates (gallery on x.ai). Marketplace starter Bots named in the docs:
  - Overheard: brand-mention digest from Reddit, HN, news and X.
  - Tradbot: personal email and calendar.
  - Meeting Recap Deck.
  - Pitch Deck Coach.
  - dr eggbot: roster setup.
  - tinkabot: wraps an API as an MCP plugin.

  — [Get started](https://docs.x.ai/grok-bot/get-started); [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works)

**Use cases page (last modified 2026-11-06, the oldest of the core pages)**
- Three-stage progression: (1) an assistant on connected apps, (2) "a Bot with a job" for repeated tasks, (3) "a team of Bots" for a bigger goal. "Every example stops for your review." — [Use cases](https://docs.x.ai/grok-bot/use-cases)
- Starter prompts relevant to a solo founder:
  - Morning briefing (inbox, calendar, Slack, docs).
  - Inbox manager.
  - Competitive intelligence.
  - Travel coordinator.
  - Meeting prep.
  - Sales development (qualify inbound leads, draft replies).
  - Invoice coordinator (match invoices to POs).
  - Content marketer (newsletter and posts).
  - Talent scout.
  - Paid media (spend vs CAC).
  - Expense manager.
  - Product performance.
  - Bug reproduction.
  - Account health.

  — [Use cases](https://docs.x.ai/grok-bot/use-cases)
- Multi-Bot "teams" the docs suggest asking the primary Bot to set up:
  - Campaign team (Sign-ups, then Launch drafts, then Fact check; Mondays 9 AM).
  - Month-end close (Invoices, then Expenses, then Exceptions; the 1st of each month).
  - Support queue (Ticket triage, then Bug repro, then Help pages; weekdays 9 AM).

  — [Use cases](https://docs.x.ai/grok-bot/use-cases)

### Inferences
- For a one-person company, the documented architecture maps well onto "primary Bot as chief of staff plus single-job Bots" (finance, inbox, sales, content). However, all Bots share one computer, Vault, connected apps and browser sessions, so separating Bots organizes work but is not a security boundary.
- Because memory is self-curated, invisible (no memory UI) and "not a source of truth," a founder should keep canonical data (prices, customer lists, books) in source systems and use Bots as operators over them.

### Gaps
- No public changelog or release-notes page for Grok Bot was found in the docs index (llms.txt lists none). The dates of specific feature changes could therefore only be inferred from page last-modified dates and in-page version notes.
- Not read: the "Files and results" page (pages/Library sharing), "Settings and notifications," "Meetings," "Tag @bot on X," and "Troubleshooting."

## 2. Supported apps / connectors (Connect apps, plugins, MCP)

### Takeaway
There is a sizable catalog of first-party plugins covering Google Workspace, Microsoft 365, Slack, GitHub, X, Notion, Linear, Asana, Stripe, Stripe Link, Shop Pay, X Money, QuickBooks Online, Zoho, WhatsApp Business and others. Custom MCP servers (remote HTTPS or local command) can be added. tinkabot can wrap any API into a plugin. App OAuth tokens stay on Cursor's connector backend. Apps are account-wide, so every Bot can use every connected account.

### Cited Findings
- How to connect: open **Connect apps** in the sidebar (Cmd/Ctrl+Shift+M), or ask a Bot ("Add the Linear app"). The Bot installs the app and shows a **Connect** card for OAuth. Finish sign-in within about 10 minutes. "Added" means installed, not authenticated. Use `@` in chat to attach an app to a task. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Custom connectors (desktop): **Add a custom connector**, with type **Remote HTTPS** (Server URL, optional headers, OAuth Client ID/secret) or **Command** (command and arguments). A Bot can also add an MCP server by URL or by a command on its computer; a command-started server becomes available to your other Bots. Private-network or private-CA servers ask for approval. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- tinkabot "wraps the API in a plugin with an MCP server and skills, tests it, and publishes it only when you say so." — [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works)
- Apps named in the Security page's network-policy host table:
  - GitHub, X, Origin.
  - Gmail, Google Calendar, Google Drive, Google Docs, Google Sheets, Google Slides, Google Ads, Google BigQuery.
  - Outlook, Outlook Calendar, OneDrive, Microsoft Teams, Microsoft Power BI.
  - Stripe Link, Shop Pay, QuickBooks Online.
  - Tailscale, Workday, WhatsApp Business.
  - Zoho CRM, Zoho Books, Zoho Desk.
  - Databricks Genie, Asana, Vanta.

  Note: WhatsApp Business and Zoho connect via `ah-api.merge.dev`, which suggests these are built on Merge's unified API. — [Security](https://docs.x.ai/grok-bot/security) (host details confirmed in search excerpt of the same page)
- Other apps named in the docs: Notion (supports a second account), Slack, Linear, Granola, Stripe, Zoom, SharePoint, 1Password, Adapter, Robinhood, Intercom, Postiz, and an **Email** app (the Bot's own address). Routine triggers also mention Sentry and PagerDuty. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps); [Use cases](https://docs.x.ai/grok-bot/use-cases); [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)
- The "Browse all apps" link on Use cases points to cursor.com/marketplace, i.e. the plugin catalog is Cursor's marketplace. — [Use cases](https://docs.x.ai/grok-bot/use-cases)
- An official @bot post on X announced: "Grok Bot now connects to Intuit QuickBooks. Ask about your cash flow, profit, or who still owes you, and have Grok Bot draft invoices, estimates…" (date not visible in the excerpt). — [X post](https://x.com/bot/status/2123840024747946383)
- Per-app specifics, from [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps):
  - **Gmail** can search, read, draft, send and label. It connects one mailbox at a time, and drafts keep your Gmail signature.
  - **Google Calendar** can read, create and update events, check free time and respond to invites. It can't change Meet settings or add Zoom links.
  - **Sheets/Docs/Drive** follow the account's permissions: Viewer stays view-only. Editing a Doc needs the Google Docs app.
  - **Slack** posts as the connected user, not as a separate bot, and works one workspace per connection.
  - **Stripe** connections expire a fixed time after sign-in, so you must reconnect periodically.
  - **X** plugin "needs X API credits on your X developer account."
  - **Power BI** is read-only and requires a work or school account.
  - **BigQuery** and **Databricks Genie** need admin setup (Genie) or an optional team OAuth client (BigQuery).
  - **Vanta** asks you to pick a region (US, EU or AU) at first sign-in.
  - **Shop Pay** is a wallet that checks out on Shopify stores.
- A connected app "can do only what that account can already do in that service. It cannot raise your access, and it cannot change sharing." OAuth tokens are held on Cursor's connector backend, and the Bot never receives them. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Public X content can be searched and read without connecting an X account (search, posts, mentions, quotes and reposts, trends). This is read-only. DMs, bookmarks and timeline need the X plugin. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Admin gates for company accounts:
  - Google Workspace may require IT to mark the app "Grok" as Trusted. Grok Bot signs in to Google as **Grok**, not Cursor.
  - Microsoft 365 work accounts may need admin approval for Outlook, Outlook Calendar, OneDrive and Teams.

  — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Third-party blogs (secondary, unverified) list finance plugins including "QuickBooks Online, Xero, Zoho Books, Stripe, Brex, Ramp, Mercury." — [usecarly.com](https://www.usecarly.com/blog/grok-bot-connectors/). Composio markets a QuickBooks connection for Grok Bot via its own plugin. — [composio.dev](https://composio.dev/toolkits/quickbooks/framework/grok-bot). Neither is a primary source, and Xero, Brex, Ramp and Mercury were not confirmed in the official docs I read.

### Inferences
- For a solo founder, the official catalog covers the core back-office stack: Google or Microsoft email, calendar and docs, Slack, GitHub, QuickBooks Online or Zoho Books, Stripe, Zoho CRM, WhatsApp Business and X. Gaps can be filled with custom MCP or tinkabot.
- Because Gmail connects one mailbox at a time, a founder with separate personal and business Gmail would need the Bot's own @mail.grokbot.com address or Outlook for a second inbox.

### Gaps
- No authoritative full catalog list was retrieved: the x.ai/bot marketplace and cursor.com/marketplace were not scraped. Whether Xero, HubSpot, Shopify admin, Brex, Ramp, Mercury and similar have first-party plugins is unconfirmed.
- I could not find what each QuickBooks, Zoho Books or WhatsApp Business tool can actually do (read vs write scope) in the official docs.
- grok.com/help/grok-bot/connect-plugins redirected to the Grok home page and could not be read.

## 3. The shared cloud computer and browser, local execution, Vault, email, voice, group chats, skills/routines, Team Bots, mobile: what a Bot can do vs what needs the user

### Takeaway
A Bot can browse, run shell commands and keep files on a persistent per-user cloud computer. It works while your laptop is closed and uses saved sessions, Vault logins, cards and wallets. It also has its own email address and can place US phone calls, book hotels, shop, and run scheduled or event-triggered routines. The user is needed for SSO, passkeys, CAPTCHAs, QR or device approvals, bank card verification, and approval cards. Email sent by a routine is always held as a draft.

### Cited Findings
**Cloud computer and browser**
- There is one persistent cloud computer per user, with a browser, command line and filesystem. Cookies, sign-ins, files and CLI credentials are shared by all your Bots. Each Bot gets its own screen, so Bots run in parallel, but one Bot can run only one computer-use task at a time. "The screens are separate work surfaces, not separate security boundaries." Between users, computers are "dedicated and hardware-isolated." — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- You can watch live via the computer preview. Closing the app or laptop doesn't stop cloud work. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Files: the durable shared workspace is `/workspace`. `node_modules` and virtualenvs are not saved across Update, Recover or Reset. Chats are stored outside the computer. When disk is low, the Bot offers cleanup but deletes nothing without a yes. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Computer maintenance (Settings → Computer): **Update**, **Recover** and **Reset**. Recover and Reset remove installed apps and packages and may lose very recent changes. These controls are not available on mobile. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps); [Mobile](https://docs.x.ai/grok-bot/mobile)
- Some sites block cloud traffic. The FAQ suggests signing in yourself or turning on **Route traffic through this computer** (Settings → Computer → Your computer) "so sites see your own connection." — [FAQ](https://docs.x.ai/grok-bot/faq)
- Steps that need the user (computer takeover via **Take over** / **Take control**, then **I'm done**):
  - Single sign-on or a passkey.
  - A CAPTCHA the Bot couldn't get past.
  - Approval on another device or a QR code.
  - Bank card verification.
  - Sites that explicitly require a human.

  — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps); [Vault](https://docs.x.ai/grok-bot/vault)
- Hardware security keys (e.g. YubiKey) plugged into the desktop can be used by the Bot's browser. This is on by default on macOS and Windows, not supported on Linux, and each use asks for approval. — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy)

**Local computer execution**
- The cloud computer is separate from your Mac or PC. Local command execution is set in Settings → Computer → Your computer → "Execution on this computer": **Ask every time** (default), **Always allow** or **Never allow**, per listed desktop. The docs recommend "Use **Never allow** unless a Bot has a specific reason to work on your local files." The first request shows "Allow Grok Bot and all Bots to run commands on your local computer?" — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy); [FAQ](https://docs.x.ai/grok-bot/faq)
- Phone apps: a Bot can use some phone apps, only in your own chat with a Bot you own, and only while the Grok Bot app is open in the foreground.
  - iPhone and Android: Calendar (read, add, change, delete; not repeating events; never invites), Contacts (read-only), Location (coordinates), Alarms and timers (up to 24h).
  - iPhone only: Reminders, Apple Home (lights, locks, garage doors and similar).
  - Android 1.18.0 removed reading phone notifications.

  — [Mobile](https://docs.x.ai/grok-bot/mobile)

**Vault and payments**
- Vault (Settings → Vault, requires app 0.75.2+) holds logins, cards and contact info. It is account-wide, and an item can't be limited to one Bot. Bots never see saved passwords. In Grok Bot app chats, a Bot *can* see a saved card's number and security code to type at checkout. — [Vault](https://docs.x.ai/grok-bot/vault)
- Sign-in order: Vault, then 1Password, then Secure Form. When a Bot signs up for a site and you let it choose the password, Vault generates and saves it unseen. One-time codes can be read from connected Gmail or Outlook or the Bot's own inbox. — [Vault](https://docs.x.ai/grok-bot/vault)
- CSV import from 1Password, Chrome/Edge, Safari/Apple Passwords, Firefox, Bitwarden or LastPass. The file is read locally and must be under 5 MB. — [Vault](https://docs.x.ai/grok-bot/vault)
- Payments: a saved card fills at checkout "without asking you each time, and no setting requires your approval for each use." To approve every payment, don't save the card. Wallets: Link, X Money and Shop Pay, plus a default payment method. — [Vault](https://docs.x.ai/grok-bot/vault)
- Batch payments: one order card for up to 500 card payments, with one approval covering 24 hours. Wallets need one order card per payment. A Link one-time card can be approved per purchase. — [Vault](https://docs.x.ai/grok-bot/vault)
- API keys go through a masked "secure secret card" and are never shown in chat or to the Bot. — [Vault](https://docs.x.ai/grok-bot/vault)

**Bot email address**
- You get one address at `mail.grokbot.com` (e.g. yourname@mail.grokbot.com), shared by all your Bots. It can't be renamed or deleted, and addresses are never reissued. Plus-aliases are supported (yourname+receipts@…). Reserved names such as support, admin and billing aren't allowed. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Uses: signing up for services, collecting receipts and newsletters, drafting, forwarding (app 0.75.2+), and triggering routines on incoming mail filtered by sender or domain. There is no subject filter, and by default only authenticated senders trigger. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- There is no inbox view and no new-mail notifications; you ask a Bot. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Sending limits:
  - Max 50 recipients.
  - Up to 10 attachments, 10 MB each and 25 MB total.
  - Newsletters and first-contact emails go one recipient per message with an unsubscribe link.
  - The Bot stops emailing an address after a bounce, unsubscribe or spam report.
  - Limits on emailing new people.

  — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Email from a routine "waits as a draft until you press **Send**, and there's no option for unattended sending." It isn't used in Slack threads, and Team Bots have no team address. On Cursor teams it is off by default; an admin enables "Agent Email." — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)

**Chat, voice, group chats, handoffs**
- Composer features: text, links, images, file attachments, dictation (Cmd/Ctrl+D), voice chat, voice memos from the Bot, `@` mentions of Bots, groups, routines and apps, threads, reactions, and mid-task redirection ("Stop now" halts but doesn't undo). — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)
- Voice chat: a live call with one Bot (not in groups) on desktop and phone, with voice, speed and language settings. Only one call runs at a time, and the transcript is saved as a "Voice chat" card. On iPhone you can use Siri/Shortcuts ("Start Voice Chat") and the Action Button. — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration); [Mobile](https://docs.x.ai/grok-bot/mobile)
- Phone calls: a Bot can call a business (e.g. book a table). Calls are US-only, require accepting calling terms, and each call is confirmed first. A live transcript is shown, with **Take over** to join, and a recording and transcript afterward. "Phone calls a Bot makes aren't used to train SpaceXSI's models." — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)
- Shopping and hotels: product cards with Buy now and Notify me (which creates a back-in-stock routine), order cards with an explicit Pay total, and hotel search with live prices. The Bot books on the hotel's own site after payment approval. — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)
- Group chats hold 2–6 Bots. Direct a message with `@`, Reply, or `@everyone`. Approval requests, secret and login requests, and email or Slack drafts do not appear in groups. Bot-to-group handoffs are text-only. — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)
- Bot-to-Bot handoffs: async messages, where the receiver wakes, handles the request and replies later. "There is no switch" to stop Bots messaging each other; you tell them in chat. "Every Bot reply counts toward your usage, including replies in a group and messages between Bots." A personal Bot in a Slack channel thread can't hand off. — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)

**Skills (incl. Teach a task) and routines**
- A skill is reusable instructions. Private skills are "one library shared by all your Bots" and can be enabled per Bot under Connect apps → Private skills. Team members can publish skills to their team, which requires a description. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)
- **Teach a task**: record a browser workflow from the computer view for up to 10 minutes, with no microphone audio. It produces a *draft* skill to review and test. It "may be enabled gradually" and is not available on mobile. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations); [Mobile](https://docs.x.ai/grok-bot/mobile)
- Routines are owned by one Bot. They run on a schedule or on an event: Slack (Bot mention, phrase, reaction or any message, in one channel or all), GitHub, Linear, Sentry, PagerDuty, email to the Bot's address, or webhook (POST with `Authorization: Bearer <key>`; a 200 response means the run was accepted). Event triggers are "Cursor account integrations," separate from the Slack or GitHub apps, and only new events count. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)
- Limits:
  - Up to 50 routines per Bot.
  - The 20 most recent run records are kept per routine.
  - Schedules at least 5 minutes apart.
  - 300 runs per hour per account and 200 per hour per routine.
  - A new routine waits for its next scheduled time; use **Test**, which does real work, to run it now.

  — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)
- Usage warning: "An hourly schedule, a short interval, or a Slack trigger on a busy channel can use a week of usage in a day." Grok Bot may pause routines after a long period away. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)

**Team Bots (relevant only if the founder adds collaborators)**
- These need a Team or Enterprise plan and "at least one other person on your team." Roles are Owner, Manager and Collaborator. A Team Bot works in Grok Bot, Slack, Microsoft Teams and meetings (Google Meet, Zoom, Teams). Each person's chat is private. Shared memory changes learned from collaborators need Manager approval. Shared chats run on the Bot's own computer. A Team Bot can't use your personal Vault; it uses its own Secrets and logins. — [Team Bots](https://docs.x.ai/grok-bot/team-bots); [Vault](https://docs.x.ai/grok-bot/vault)

**Mobile**
- The iOS and Android apps reach the same Bots, conversations, routines, connectors and cloud computer. From the phone you can:
  - Message Bots, watch or take over the computer, and approve actions.
  - Pause, resume and add routines. Testing routines requires desktop.
  - Use the share sheet to send to your primary Bot.
  - Use Siri Shortcuts and Live Activities (iPhone).

  Only monthly individual plans can be bought in-app. — [Mobile](https://docs.x.ai/grok-bot/mobile)

**Plans/usage (context)**
- Grok Bot is included in Premium, Super and Ultra on The X Subscription, but not Plus or Free. On The X Subscription it "draws from the same weekly usage pool as Cursor and the Grok apps," with prepaid credit past the pool. Legacy Cursor paid plans and linked SuperGrok or X Premium+ accounts also work. There is a trial usage credit with a 7-day window. — [FAQ](https://docs.x.ai/grok-bot/faq); [Get started](https://docs.x.ai/grok-bot/get-started)

### Inferences
- For a solo founder, the main human-in-the-loop points are logins (SSO, passkeys, CAPTCHAs), approval cards, and pressing Send on routine-generated email drafts. Truly unattended outbound email from routines is not possible by design.
- Saving a card in Vault means purchases proceed without per-purchase approval. Founders wanting spend control should use Secure Form one-offs, Link one-time cards, or explicit "Ask first" purchase rules.
- Routines and Bot-to-Bot chatter are the main usage risk. A multi-Bot "team" with frequent schedules can exhaust weekly usage quickly.

### Gaps
- No pricing figures (weekly usage amounts per tier) were collected. These are covered by docs.x.ai/x-subscription pages not read here.
- The computer's specs (CPU, RAM, disk size) and OS are not documented on the pages read.
- The "Meetings" page (Bots joining Google Meet, Zoom or Teams) was not read. It is unclear from what I read whether personal Bots, not only Team Bots, can join meetings.

## 4. Recent changes (with dates)

### Takeaway
The product launched in beta on Aug 11, 2026 for desktop and iOS. Since then, docs show Android apps, the primary Bot, removal of personal-Bot descriptions and Bot settings pages, Vault (0.75.2+), a new 1Password integration, an agent email address, X Chat access, and a move of new customers onto The X Subscription with a shared usage pool. Most core docs pages were last modified Nov 19–23, 2026.

### Cited Findings
- Launch: "Introducing Grok Bot," dated Aug 11, 2026. It was "in beta," available for SuperGrok, SuperGrok Plus and SuperGrok Heavy; Cursor Pro, Pro+ and Ultra; and Cursor Teams Standard and Premium, "on desktop and iOS." It said Grok Bot "comes with its own usage, separate from your Grok and Cursor plans." Enterprise was waitlist-only. — [x.ai news](https://x.ai/news/introducing-grok-bot)
- Changed since launch:
  - Current FAQ: on The X Subscription ("where new customers start") Grok Bot "draws from the same weekly usage pool as Cursor and the Grok apps." This contradicts the launch statement about separate usage, at least for X Subscription customers. — [FAQ](https://docs.x.ai/grok-bot/faq) vs [launch post](https://x.ai/news/introducing-grok-bot)
  - Android is now supported (Android 9+). — [Mobile](https://docs.x.ai/grok-bot/mobile)
  - Enterprise is now supported via admin enablement. — [FAQ](https://docs.x.ai/grok-bot/faq)
- Personal Bots: "Personal Bots no longer have a description or a **Bot settings** page; to change what a Bot does, tell it in chat. A Team Bot still has a description." — [Bots](https://docs.x.ai/grok-bot/bots) (page last updated Nov 23, 2026)
- Primary Bot introduction: the app shows "Introducing your primary Bot" to users without one. — [Bots](https://docs.x.ai/grok-bot/bots). The initiative page (last modified 2026-11-19) describes primary-Bot check-ins. — [Initiative](https://docs.x.ai/grok-bot/initiative)
- 1Password: "The new 1Password integration is rolling out gradually." It requires 1Password 8.12.42+ and works with Personal and Family accounts, using only the Personal/Private vault. It "no longer uses a service account," so prior users must reconnect. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- App versions referenced:
  - Vault and email forwarding need Grok Bot 0.75.2+.
  - Android 1.18.0 removed notification reading and has a profile-edit blank-screen bug fixed in 1.19.0.
  - Phone 1.19.0 adds an M365 admin-approval message and "Connect on your computer" for some providers.
  - Phone 1.18+ ends voice chat on audio interruption.

  — [Vault](https://docs.x.ai/grok-bot/vault); [Mobile](https://docs.x.ai/grok-bot/mobile); [Bots](https://docs.x.ai/grok-bot/bots); [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps); [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)
- Marketing vs docs on teaching: the launch post claims a Bot "watches the steps… saves your workflow as a routine… and runs it on its own next time." Current docs describe Teach a task as producing a *draft skill* (not a routine), limited to 10 minutes, rolled out gradually, and needing added decision rules and approval boundaries. — [launch post](https://x.ai/news/introducing-grok-bot) vs [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)

### Inferences
- Any book content written against launch-era descriptions (separate usage, iOS-only mobile, Bot settings and description fields, routine-from-demonstration) is outdated as of November 2026.
- The heavy cluster of Nov 19–23 doc edits suggests the product is changing weekly. Specific UI labels should be treated as perishable.

### Gaps
- No dated changelog to pin exactly when the primary Bot, the description removal, Vault or the agent email address shipped. Only page last-modified dates and app version numbers are available.
- The date of the QuickBooks announcement on X is not visible in the retrieved excerpt.

## 5. Gradual rollouts and known issues

### Takeaway
The docs explicitly flag several gradual rollouts: Teach a task, the new 1Password integration and X Chat. They also flag known issues: a shared routine rate-limit bug, Zoom OAuth error 4700, SharePoint application-permission redirect errors, and several mobile-version bugs. Auto Review and prompt-injection defenses are explicitly not guarantees.

### Cited Findings
- Gradual rollouts:
  - **Teach a task** "may be enabled gradually"; if not visible, create skills from written instructions. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)
  - **New 1Password integration** "is rolling out gradually." The phone message "1Password can only be set up on a Mac" means it hasn't reached your account. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
  - **X Chat** support "is rolling out gradually" and needs the latest X app. It is not available for company-managed domains, team Cursor accounts or legacy request-based plans. — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration)
  - **Agent email** may show "Agent email is not enabled for this account." It is off by default on Cursor teams. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
  - Org controls "depend on the organization's rollout and plan." — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy)
- Known issues:
  - **Routine rate limit**: some runs fail with "Automation run rate limit exceeded" because of a limit all Grok Bot routines share, even below your own limits. It is "a known issue that is being fixed," and failed runs aren't retried automatically. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations)
  - **Zoom error 4700** (Invalid redirect) from the desktop app, with "no workaround yet." — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
  - **SharePoint AADSTS50011** with Application-level permissions; use Delegated permissions instead. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
  - **iPhone 1.18.0 + iOS 26**: Vault New item > Login can't be saved; fixed in 1.19.0. On the phone, saved cards can't be edited yet. — [Vault](https://docs.x.ai/grok-bot/vault)
  - **Android 1.18.0**: blank or error screen after editing Bot name or picture; fixed in 1.19.0. — [Bots](https://docs.x.ai/grok-bot/bots)
  - Some providers (Adapter, Robinhood, Intercom; Postiz on iPhone) can't finish sign-in on the phone and must be connected on desktop. — [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Structural limitations stated in the docs:
  - Auto Review checks "lower the risk… but they don't remove it."
  - Bots are not isolated from each other.
  - Some websites block cloud traffic.
  - Stripe sessions expire on a fixed timer.
  - The X plugin needs paid X API credits.

  — [How Grok Bot works](https://docs.x.ai/grok-bot/how-grok-bot-works); [FAQ](https://docs.x.ai/grok-bot/faq); [Computer and apps](https://docs.x.ai/grok-bot/computer-and-apps)
- Spending cap caveat: the on-demand cap "does not stop a Bot in the middle of a run, so a running task can go a little past it." — [FAQ](https://docs.x.ai/grok-bot/faq)

### Inferences
- A solo founder should verify on their own account whether Teach a task, 1Password, X Chat and agent email are enabled before relying on them in a workflow, and should build manual reruns or alerting around routines because of the rate-limit bug.

### Gaps
- No public status page or issue tracker was found to confirm whether the routine rate-limit bug or Zoom 4700 has since been resolved.
- The Troubleshooting page (last modified 2026-11-23) was not read and may list further known issues.
