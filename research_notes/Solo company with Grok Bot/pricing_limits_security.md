# Grok Bot for a solo founder: pricing, plans, usage limits, security/privacy, and practical constraints

Research date: 2026-11-29. Primary sources are SpaceXSI's docs at docs.x.ai (fetched as `.md`, cache dates 2026-11-27 to 2026-11-29), the Aug 11, 2026 launch post, and DevOps.com (Oct 15, 2026). The canonical plan matrix at grok.com/help/grok-bot/plans **could not be retrieved**: the scraper was redirected to the grok.com chat home page. Figures that appear only on that page are listed under Gaps.

## 1. Plans, prices, required accounts, the Weekly usage limit, and the on-demand monthly limit

### Takeaway
New customers sign up through **The X Subscription**, and Grok Bot comes with Premium ($30/mo), Super ($100/mo) and Ultra ($200/mo). Plus ($8) and Free do not include it. There is no separate Grok Bot subscription. Bot usage draws on one weekly pool that the seat shares with Grok chat and Cursor. Once that pool runs out, work continues on prepaid Additional Usage credits up to a monthly cap you choose. Legacy Cursor and SuperGrok customers can stay on their old plans. On those plans the overflow meter is called "On-demand usage" and is billed through Cursor. Grok Bot always signs in with a **Cursor account**.

### Cited Findings
**The X Subscription (current plans for new customers)**
- List prices: Free $0 (Limited usage); Plus $8/mo or $80/yr (Base usage); **Premium $30/mo or $300/yr ($25/mo), 4x usage**; **Super $100/mo or $1000/yr ($84/mo), 15x**; **Ultra $200/mo or $2000/yr ($167/mo), 50x**. Prices exclude sales tax. — [X Subscription Pricing](https://docs.x.ai/x-subscription/pricing.md)
- "Grok Bot is included on Premium, Super, and Ultra. Plus does not include Grok Bot." Bot usage "draws from that seat's shared weekly usage pool, not a separate additive pool." — [X Subscription Pricing](https://docs.x.ai/x-subscription/pricing.md); [Grok Bot on The X Subscription](https://docs.x.ai/x-subscription/grok-bot.md)
- The shared included pool covers Grok Bot usage plus Grok models across Grok and Cursor. Third-party models in Cursor are not included and "use these credits from the first use". — [X Subscription Pricing](https://docs.x.ai/x-subscription/pricing.md)
- Team seats cost Premium $30, Super $100 and Ultra $200 per seat. Each seat gets the same usage as the matching individual tier, and tiers can be mixed. Plus is not available for teams. — [X Subscription Pricing](https://docs.x.ai/x-subscription/pricing.md)
- The X Subscription launched Oct 12, 2026 and is rolling out gradually. SpaceXSI says Premium at $30 "replaces SuperGrok, Cursor Pro, and X Premium+, which together ran about $90 a month". Super adds priority model access at peak hours. — [DevOps.com, Oct 15 2026](https://devops.com/one-bill-for-grok-cursor-and-x-what-spacexs-bundle-means-for-dev)
- Unifying accounts under The X Subscription is **permanent** ("can't be undone, and Support can't undo it"). It cancels the old Cursor and Grok subscriptions with a prorated refund. Cursor bought through the Apple App Store must be cancelled with Apple. Switching is optional for existing customers. — [Grok Bot on The X Subscription](https://docs.x.ai/x-subscription/grok-bot.md); [Pricing](https://docs.x.ai/x-subscription/pricing.md)
- The weekly pool "covers eligible first-party usage only". It is "shared across eligible Grok and Cursor surfaces ... rather than split into separate product quotas", and "usage rates vary by product, so different activities can draw different amounts". — [Usage limits](https://docs.x.ai/x-subscription/usage-limits.md)
- Past the pool, usage becomes Additional Usage paid from prepaid credits (top-ups). Auto Top-up is off unless you turn it on. Spending caps can limit paid Additional Usage. — [Usage limits](https://docs.x.ai/x-subscription/usage-limits.md); [Spending caps](https://docs.x.ai/x-subscription/spending-caps.md)
- There are four separate controls: the shared weekly pool, the prepaid balance, the **monthly additional usage limit** (a hard stop), and Auto Top-up. Additional Usage stops when the balance is empty or the monthly cap is reached. Spend alerts "do **not** stop usage". These are managed under **Additional usage credits** at grok.com/dashboard. — [Spending caps](https://docs.x.ai/x-subscription/spending-caps.md)

**Legacy Cursor / SuperGrok path**
- On a legacy Cursor plan, Grok Bot comes with every paid individual plan and with Cursor Teams. **Pro** includes "weekly usage", **Pro+** "generous weekly usage" and **Ultra** "the highest weekly usage". When the **Weekly usage limit** runs out, work continues as **On-demand usage** if enabled, billed through Cursor. Usage is metered on the Cursor account, not on Grok or X. — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md)
- You can link an individual SuperGrok, SuperGrok Plus, SuperGrok Heavy or X Premium+ account. **SuperGrok Lite and Grok Enterprise cannot link.** A seat on a self-serve Grok Business plan signs in with "Sign in with Grok" instead. — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md)
- A Cursor plan and a linked SuperGrok **do not add together**. Grok Bot uses whichever grants more weekly usage. Tier equivalences: Pro = SuperGrok = X Premium+; Pro+ = SuperGrok Plus; Ultra = SuperGrok Heavy. A link is **permanent** and cannot be moved without support. After a SuperGrok upgrade, allow up to 24 hours for the Weekly usage limit to change. — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md)
- The Grok app's "Weekly SuperGrok Limit" and Grok Bot usage are "two separate meters for two products". — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md)
- To stop charges on a legacy plan, turn off on-demand or set a cap at **Settings → Usage & billing → On-demand monthly limit**, or at cursor.com/dashboard → Spending → Monthly Limit. "The cap does not stop a Bot in the middle of a run, so a running task can go a little past it." With on-demand off, Grok Bot stops when weekly usage runs out and resumes at the reset. — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md)
- Usage & billing shows My plan, Usage limits (weekly % used and reset time), Grok Bot usage (By Bot / By source), Additional usage (Credits/Auto top-up/Monthly additional usage limit, or the On-demand monthly limit) and Resets. — [Settings and notifications](https://docs.x.ai/grok-bot/settings-and-notifications.md)
- A **usage limit reset** sets weekly usage back to 0% immediately. Resets have expiry dates and there is a waiting period between uses. You can earn them by referring friends. The phone app offers a reset only once you hit the limit, because "using a reset early gives up the usage you have left". — [Settings and notifications](https://docs.x.ai/grok-bot/settings-and-notifications.md); [Mobile](https://docs.x.ai/grok-bot/mobile.md)
- **Free trial**: some accounts get a usage-credit trial with a 7-day window. It never converts to paid. It is drawn down by "agent steps and tokens rather than the number of messages", and "one big task can use all of it". An App Store trial is different: Apple runs it, and it converts to a paid subscription unless cancelled. Android has no in-app trial. — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md); [Mobile](https://docs.x.ai/grok-bot/mobile.md)
- Phone in-app purchase offers **only monthly individual plans**. Yearly, Teams and Enterprise plans are bought on cursor.com. On-demand must be enabled on the web. — [Mobile](https://docs.x.ai/grok-bot/mobile.md)
- Refunds: Grok Bot has no separate refund path. Spent prepaid credit and consumed on-demand usage are not refundable. — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md)
- Model routing does not change per-token cost: "Routing a task to Opus 5.5 doesn't change what it costs you per token." Usage appears as "Grok Bot usage", not by model. — [Grok Bot FAQ](https://docs.x.ai/grok-bot/faq.md)
- **Conflicting/outdated:** at launch (Aug 11, 2026), SpaceXSI said "Grok Bot comes with its own usage, separate from your Grok and Cursor plans, so anything you hand off to a Bot won't count against your existing usage". Launch eligibility was SuperGrok/Plus/Heavy, Cursor Pro/Pro+/Ultra and Cursor Teams Standard/Premium. — [Introducing Grok Bot](https://x.ai/news/introducing-grok-bot). Under The X Subscription (from Oct 12, 2026) Bot usage **shares** one pool with Grok and Cursor. — [Pricing](https://docs.x.ai/x-subscription/pricing.md). The "separate usage" claim now appears to hold only for legacy Cursor-account metering (Grok app vs Grok Bot meters). It does not hold on The X Subscription.

### Inferences
- For a new solo founder, the realistic entry point is **Premium at $30/mo ($25/mo billed annually)**. Super ($100) gives about 3.75x Premium's pool (15x vs 4x) plus Meetings (see §3). Premium is the minimum tier that includes Grok Bot.
- Treat the overflow meter as the main financial risk. Set a **monthly additional usage limit** and leave Auto Top-up off. Alerts alone do not stop spend, and a running task can overshoot the cap slightly.
- Heavy Cursor or Grok chat use cuts into Bot capacity on The X Subscription, because all three draw on one pool.
- Account unification and SuperGrok linking are both irreversible, so a founder should pick the "primary" Cursor account before doing either.

### Gaps
- **Not published**: absolute size of the weekly pool in tokens or dollars for any tier. Only the multipliers (4x/15x/50x vs Plus "Base") are given, and it is not stated whether the multipliers apply to Grok Bot usage in the same proportion.
- **Not published**: the exact reset day/time. The UI shows it per account.
- Not retrieved: grok.com/help/grok-bot/plans (the "canonical plan and usage matrix") redirected to the Grok home page, so any per-plan Grok Bot numbers there are missing.
- Legacy Cursor Pro/Pro+/Ultra **dollar prices** are not stated in the Grok Bot docs. Training-data figures (Pro $20, Pro+ $60, Ultra $200 per month as of 2025) are unverified for Nov 2026 and should not be cited without checking cursor.com/pricing.
- Rate at which Additional Usage credits are consumed by Grok Bot work (per-token price) is not published. The docs link a "Cursor Token Rate" page that was not fetched.
- Size of the free-trial credit is not published.

## 2. How routines, Test runs, and voice consume usage; hard limits

### Takeaway
Every routine run and every **Test** run spends usage, because both do real work. A routine that never fires costs nothing. Published hard limits: **50 routines per Bot**, the **20 most recent run records** kept per routine, schedules **at least 5 minutes apart**, **300 runs/hour across all routines** and **200 runs/hour per routine**. Auto-review allows **20 Allow and 20 Ask-first rules**. Approvals raised by background work expire after **30 minutes**. Voice chat and dictation are documented features, but **their usage cost is not published**.

### Cited Findings
- "Each run spends usage ... An hourly schedule, a short interval, or a Slack trigger on a busy channel can use a week of usage in a day." "A routine that never runs doesn't spend usage; **Test** does, because it performs the work." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- "A Bot can own up to 50 routines, and the app keeps the 20 most recent run records for each routine. Routine schedules must be at least five minutes apart." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- "All of your routines together can run up to 300 times an hour, and each routine up to 200 times an hour." Runs past either limit fail with `Automation run rate limit exceeded`. A known bug can trigger this error from a limit shared across all Grok Bot routines, and such runs **are not retried automatically**. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- A new routine does not run when it is created; it waits for its next scheduled time. Test runs "can navigate websites, change files, and call connected tools". Testing requires the desktop app. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md); [Mobile](https://docs.x.ai/grok-bot/mobile.md)
- Triggers: schedule, Slack (mention / phrase / reaction / any message), GitHub, Linear, Sentry, PagerDuty, email to the Bot's address, and webhook (POST with `Authorization: Bearer <key>`; a `200` means a run started, not that it finished). Only new events count. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- "To control unattended usage, Grok Bot may ask whether to keep routines running after a long period away and pause them if there is no response." — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Schedules follow **Settings → General → Bot → Timezone**; Auto-detect follows the current computer. — [Settings and notifications](https://docs.x.ai/grok-bot/settings-and-notifications.md)
- Approvals raised by a routine, an incoming message or other background work **expire after 30 minutes**. Approvals in a chat you started wait indefinitely. — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Email a Bot writes on its own, including from routines, "waits as a draft until the member presses Send". — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Teach a task records for up to 10 minutes with no microphone audio, and is rolling out gradually. — [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md)
- Voice: dictation (`Cmd/Ctrl+D` on desktop), live **voice chat** on desktop, iPhone and Android (one Bot at a time, one call at a time, not in group chats), and Bot **voice memos**. — [Message and collaborate](https://docs.x.ai/grok-bot/chat-and-collaboration.md); [FAQ](https://docs.x.ai/grok-bot/faq.md)
- On The X Subscription, the shared pool "inside Grok ... covers chat, image generation, voice, and Grok Bot" (reporter's description). — [DevOps.com](https://devops.com/one-bill-for-grok-cursor-and-x-what-spacexs-bundle-means-for-dev)
- Other limits: Auto-review rules cap at 20 Allow + 20 Ask first, ≤1,000 characters each. "Always allow" replaces the oldest Allow rule once 20 exist. — [Approvals, security, and privacy](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md). Vault CSV import must be under 5 MB. Batch card payments allow up to 500 payments per order card, and one approval covers 24 hours. — [Vault](https://docs.x.ai/grok-bot/vault.md). Each Bot runs one computer-use task at a time on its own screen of the shared computer. — [FAQ](https://docs.x.ai/grok-bot/faq.md)
- Phone-app permission cards wait up to five minutes. A permission granted within an hour lets the Bot resume. Phone alarms can be set at most 24 hours ahead. — [Mobile](https://docs.x.ai/grok-bot/mobile.md)

### Inferences
- With routines at least 5 minutes apart, one routine tops out at about 12 scheduled runs/hour, well under the 200/hour per-routine ceiling. The 200/300 caps matter mainly for event and webhook triggers.
- For a solo founder, the usage risk is frequency, not the count limits. A few hourly routines or a broad Slack listener can exhaust a Premium pool in a day, according to the docs' own warning.
- Because background approvals expire after 30 minutes, unattended routines that hit an approval simply stall. Design routines to draft and report, and keep execution in attended chats.

### Gaps
- **Not published**: how much usage a voice chat minute, dictation or a voice memo consumes, and whether voice is metered differently from text.
- **Not published**: per-run cost of a typical routine, or any calculator. Usage is measured by "agent steps and tokens".
- Number of Bots per account and concurrent Bot limits are not published. Concurrency is described only qualitatively.
- No published cap on cloud computer disk/CPU. The mobile app lets you "check its disk space", but no quota is stated.

## 3. Enterprise-only features vs what an individual gets

### Takeaway
An individual gets the full agent: a cloud computer, Bots, routines, connectors, Vault, personal Auto-review rules, local-execution control and desktop routing. Teams get member-level admin basics. Most governance is **Enterprise only**: network allow/blocklists, team-enforced Auto-review, audit logs, Action Recording, inference hooks, data-retention timers, SCIM, Team Setup Scripts/Secrets, sudo control and computer management. **Meetings** require Team, Enterprise, Super or Ultra, so Premium individuals do not get it.

### Cited Findings
- Enterprise only on the Grok Bot dashboard: the org-wide enable switch, **Network Controls**, **Team Setup Scripts**, **Team Secrets**, **Action Recording**, **Allow Local Egress Routing**, **Allow Sudo on Bot Computers**, **Enforce Auto-review** with team rules, **Inference Hooks**, and computer management. Audit logs, OpenTelemetry Export, the MCP allowlist and SCIM are also Enterprise only. "Self-serve Teams do not see those settings." — [Grok Bot security](https://docs.x.ai/grok-bot/security.md)
- Enterprise-only **Data Retention** auto-deletes inactive Bots (60–365 days), computers (30–365 days) and messages (30–365 days). — [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- Available to team admins on Teams and Enterprise: Team Rules, Cloud Agent delegation, public template sharing, Bot sharing, Allow Shared Logins, the Execution on Local Computer ceiling, Page sharing, Agent Email (off by default), and Microsoft Teams. — [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- "Meetings are available on Team, Enterprise, Ultra, and Super plans." — [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- "A separate Grok Bot spend cap is not available today. Account-level on-demand controls apply." — [Teams and enterprises FAQ](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- On self-serve team plans, seats do not share weekly pools, but the team shares a prepaid Additional Usage balance. Admins can set team-wide and per-member monthly caps. Enterprise limits follow the contract. — [Usage limits](https://docs.x.ai/x-subscription/usage-limits.md); [Spending caps](https://docs.x.ai/x-subscription/spending-caps.md)
- Without Network Controls, a team's computers default to **allow-all** network access. — [Grok Bot security](https://docs.x.ai/grok-bot/security.md)
- At launch, "Enterprise users can join a waitlist for future access". Now Enterprise admins enable Grok Bot from cursor.com/dashboard/bot. — [Introducing Grok Bot](https://x.ai/news/introducing-grok-bot); [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)

### Inferences
- A one-person company cannot practically get network egress filtering, action audit logs or inference-hook DLP without an Enterprise contract. It has to rely on personal Auto-review rules, approvals, least-privilege logins and local-execution settings.
- Without Action Recording, the founder's audit trail is the chat transcript plus routine run history (20 runs per routine). Bots should be asked to keep their own action logs or pages for important work.

### Gaps
- Enterprise pricing and minimum seats are not published ("contact your Cursor account team").
- Not stated whether a single-seat self-serve team gets anything materially different from an individual beyond the admin toggles.

## 4. Security and privacy controls a solo operator should configure

### Takeaway
The security model is per-user isolation in a Firecracker microVM, no access by default, model-based **Auto Review** with your own **Ask first / Allow automatically** rules, per-command local-execution approval, and a **Vault** that fills credentials without showing them to the model. The main caveats: all your Bots share one computer and every login on it, so separate Bots are not a security boundary. Saved Vault cards pay without per-use approval. Auto Review is model-based and does not cover memory writes or most settings changes. Prompt-injection defenses "reduce, but do not eliminate" risk.

### Cited Findings
**Auto Review and approvals**
- Auto Review is an independent review model that evaluates risky actions (shell commands, app calls, computer use, automation writes, Cloud Agent/subagent launches). It can allow, require approval or deny. It is **on by default**. With it off, the Bot runs actions without checking them and Custom Rules are ignored but kept. — [Security](https://docs.x.ai/grok-bot/security.md); [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- "Ask first rules always stop matching actions." "Allow automatically" rules let matching actions proceed "only when the automated review does not identify another reason to stop". If both match, Ask first wins. Built-in safety checks always apply. Rules are saved to the account and apply on all devices. — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- Recommended rules are narrow, for example "Ask first before sending any external email" or "Allow automatically when running `git status` in `/workspace/reports`". Avoid "allow everything in the browser". Suggested Ask-first categories: production deployments, external email, payments, accepting legal terms. — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md); [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- Card buttons: **Allow once** saves no rule. **Always allow** saves an Allow rule. **Deny** means the Bot won't retry until you send another message. "Do not approve an action whose target or effect you cannot identify." Prefer Allow once for anything touching accounts, money or shared resources. — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md); [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- Auto Review "does not review every side effect. Memory writes and most settings changes are examples." It should complement least privilege. — [Security](https://docs.x.ai/grok-bot/security.md)
- Auto Review considers only what you asked in your own messages. Text from email or web pages "doesn't count as your request". A forward, or an email with an attachment Auto Review can't fully read, always waits for approval. — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)

**Local execution and routing**
- **Settings → Computer → Your computer → Execution on this computer** offers Ask every time (default), Always allow, or Never allow, set per desktop. The docs recommend **Never allow** unless a Bot has a specific reason to work on local files. These settings don't restrict the cloud computer. — [Security](https://docs.x.ai/grok-bot/security.md); [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)
- **Route traffic through this computer** sends the Bot computer's web traffic through your desktop's IP. Only one computer routes at a time. Private/VPN addresses are blocked unless allowed by the organization. — [Settings and notifications](https://docs.x.ai/grok-bot/settings-and-notifications.md)
- Hardware security keys (e.g. YubiKey) plugged into the desktop can be used by the Bot's browser. This is on by default on macOS and Windows, not supported on Linux, and every use asks for approval. — [Approvals](https://docs.x.ai/grok-bot/approvals-security-and-privacy.md)

**Vault and secrets**
- Vault holds logins, cards and contact info, and requires Grok Bot 0.75.2+. The Bot never sees saved passwords. It **can** see contact info, which logins exist, and, in Grok Bot app chats, a saved card's **number and security code**. Vault is account-wide, so every Bot can use every item, and items cannot be limited per Bot. Vault is not available on Team Bots. — [Vault](https://docs.x.ai/grok-bot/vault.md)
- "A card saved in Vault fills in at checkout without asking you each time, and no setting requires your approval for each use." To approve every payment, don't save the card: uncheck "Securely save to Bot's vault", or remove it. — [Vault](https://docs.x.ai/grok-bot/vault.md)
- Sign-in order is Vault, then a connected password manager (e.g. 1Password), then a Secure Form. SSO, passkeys, CAPTCHAs and bank verification go to a computer takeover. API keys go in a masked "secure secret card" that is kept out of the transcript and away from the model. Never paste passwords or OTPs into chat. — [Vault](https://docs.x.ai/grok-bot/vault.md); [Security](https://docs.x.ai/grok-bot/security.md)
- Connector OAuth tokens stay on Cursor's backend and are never stored on the computer. Bots act as the signed-in member and have no separate identity. — [Security](https://docs.x.ai/grok-bot/security.md)

**Shared computer boundary**
- "Every Bot on your account uses one persistent cloud computer ... Do not use separate Bots as a security boundary." Each user gets a dedicated Firecracker microVM with hardware-level separation from other users. — [FAQ](https://docs.x.ai/grok-bot/faq.md); [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- "When a workload needs its own computer and credential set, give it its own Cursor user." Deleting a Bot does not remove computer files or browser sessions. — [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md); [Security](https://docs.x.ai/grok-bot/security.md)
- Sharing a Bot template exposes its configuration, but not the computer, logins or history. Strip secrets before sharing. — [FAQ](https://docs.x.ai/grok-bot/faq.md)

**Prompt injection**
- Outside content is marked as untrusted. Auto Review checks actions against the member's request, and the defenses beneath it don't depend on model judgment (network policy, approvals, per-user isolation). "These controls reduce, but do not eliminate, risk from malicious content." — [Security](https://docs.x.ai/grok-bot/security.md)

**Data, models, residency, privacy**
- There is no model picker. Each request goes to "a first-party SpaceXSI model or a third-party model from a provider on the [sub-processor list](https://trust.cursor.com/subprocessors)", and the mix can change. Users cannot be routed to or away from a model, and the team model allowlist does not apply. — [FAQ](https://docs.x.ai/grok-bot/faq.md); [Security](https://docs.x.ai/grok-bot/security.md)
- Grok Bot "requires cloud data storage, so Legacy Privacy Mode is not supported". With (current) Privacy Mode enabled, customer data is not used for training. When the setting can't be verified, the system defaults to not training. Training opt-out follows Cursor account settings. — [FAQ](https://docs.x.ai/grok-bot/faq.md); [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- ZDR "follows Cursor's existing provider agreements". Providers don't keep prompts or outputs, and Grok Bot adds no separate control. Providers may run abuse classifiers and store flagged data. — [Security](https://docs.x.ai/grok-bot/security.md)
- Grok Bot computers run in the **United States**. Cursor's US-only data residency program, which keeps inference, processing and storage in the US, requires enrolling through the account team. — [Security](https://docs.x.ai/grok-bot/security.md)
- Retention: computers keep files and browser sessions on a durable disk, and hibernation is not deletion. Under the DPA, data is deleted or returned within 30 days of written direction after the service ends. Daily encrypted backups cover the control plane. There is no customer point-in-time restore of a computer. Account deletion removes all data within 30 days, and deleting Grok Bot means deleting the whole Cursor account. — [Security](https://docs.x.ai/grok-bot/security.md); [FAQ](https://docs.x.ai/grok-bot/faq.md)
- Hosting is Cursor-hosted only. On-prem and bring-your-own-image deployments are not supported. Egress uses shared static IPs, and dedicated IPs are not available. — [Security](https://docs.x.ai/grok-bot/security.md)
- Certifications: Anysphere holds ISO/IEC 27001 and ISO/IEC 42001 (issued by Schellman), and Grok Bot is in scope. — [Security](https://docs.x.ai/grok-bot/security.md)

**xAI/SpaceXSI and Cursor/Anysphere relationship**
- SpaceXSI is "the AI unit formerly known as xAI". SpaceX absorbed xAI in February 2026, agreed in June to buy Anysphere (Cursor) for $60B in stock, and closed in August. — [DevOps.com](https://devops.com/one-bill-for-grok-cursor-and-x-what-spacexs-bundle-means-for-dev)
- Cursor "became part of SpaceXSI on August 14", per [x.ai: Grok Bot customer support](https://x.ai/news/grok-bot-customer-support). Cursor announced it "is now part of @SpaceX" ([Cursor on X](https://x.com/cursor_ai/status/2088249881718919393)).
- In practice: Grok Bot runs on Cursor's servers and authentication. Data settings, the DPA, sub-processors and certifications are Cursor/Anysphere's (trust.cursor.com, cursor.com/terms/dpa). Docs and branding are SpaceXSI's (docs.x.ai, x.ai/bot). — [Security](https://docs.x.ai/grok-bot/security.md); [FAQ](https://docs.x.ai/grok-bot/faq.md)

### Inferences
Recommended solo-founder baseline, synthesized from the docs:
1. Keep Auto Review on.
2. Add narrow **Ask first** rules for external email/messages, publishing, payments/purchases, deletions, permission changes, production changes and accepting legal terms.
3. Set Execution on this computer to **Never allow**.
4. Don't save a card in Vault if you want per-payment approval. Use a Link one-time card or a Secure Form instead.
5. Sign the Bot browser out of accounts it no longer needs.
6. Use scoped or service accounts.
7. Never treat Bots as separate security compartments. Use a second Cursor user for sensitive workloads such as finance or banking.
8. Remove sensitive files from `/workspace` after jobs.

Founders under contractual data-residency or sub-processor restrictions should note that model selection cannot be restricted, and US-only residency requires contacting an account team, which may not be offered to individuals.

### Gaps
- Not stated whether US-only data residency enrollment is available to individual/Premium customers or only to Enterprise. The docs say "contact your account team".
- Not stated whether "Privacy Mode" (non-legacy) is on by default for individual accounts on The X Subscription.
- No SOC 2 mention found in the Grok Bot docs (only ISO 27001/42001).

## 5. Availability: platforms, regions, waitlists, gradual rollouts

### Takeaway
Grok Bot runs on macOS, Windows and Linux desktops, iPhone/iPad (iOS/iPadOS 18+) and Android 9+. You can also reach your Bots in X Chat, by tagging @bot on X, and through Team Bots in Slack and Microsoft Teams. Several features roll out gradually (The X Subscription itself, Teach a task, iPhone push, Pages, some settings). Computers run only in the US. A list of supported countries or regions was not found.

### Cited Findings
- Platforms: macOS (Apple silicon and Intel); Windows x64/Arm64; Linux x64/Arm64 (.deb, .rpm, AppImage); iPhone iOS 18+; Android 9+; iPad with iPadOS 18+. The desktop app is downloaded from x.ai/bot or cursor.com/dashboard/bot. — [FAQ](https://docs.x.ai/grok-bot/faq.md); [Get started](https://docs.x.ai/grok-bot/get-started.md)
- Apps: [App Store id6794501026](https://apps.apple.com/app/id6794501026), [Google Play ai.x.grok.bot](https://play.google.com/store/apps/details?id=ai.x.grok.bot). — [Mobile](https://docs.x.ai/grok-bot/mobile.md)
- Other surfaces: X Chat, tag @bot on X, and Team Bots in Slack and Microsoft Teams. — [FAQ](https://docs.x.ai/grok-bot/faq.md); [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md)
- Launched in **beta on Aug 11, 2026** on **desktop and iOS**, with an Enterprise waitlist. Android support came later (date not found). — [Introducing Grok Bot](https://x.ai/news/introducing-grok-bot); current platform list in [FAQ](https://docs.x.ai/grok-bot/faq.md)
- Gradual rollouts: "Sections depend on your account and rollout". Teach a task "may be enabled gradually". "On iPhone, push delivery is rolling out gradually." Pages and Slack Workspace Access controls appear "as it reaches your team". The X Subscription is "happening gradually, so not every account sees it yet" (Oct 2026). — [Settings](https://docs.x.ai/grok-bot/settings-and-notifications.md); [Skills and routines](https://docs.x.ai/grok-bot/skills-routines-and-automations.md); [Teams and enterprises](https://docs.x.ai/grok-bot/teams-and-enterprises.md); [DevOps.com](https://devops.com/one-bill-for-grok-cursor-and-x-what-spacexs-bundle-means-for-dev)
- Mobile limits: you can't update or recover the computer from mobile, Test needs desktop, and some advanced desktop controls and Teach a task are desktop only. Phone apps (Calendar, Contacts, Location, Alarms; Reminders and Home on iPhone only) work only while the app is open and only in your own 1:1 chat with your own Bot. — [Mobile](https://docs.x.ai/grok-bot/mobile.md)
- Languages: 38 app languages on desktop and phone per the FAQ. The settings page says "more than 20" and that the phone list is shorter. These figures conflict. — [FAQ](https://docs.x.ai/grok-bot/faq.md) vs [Settings](https://docs.x.ai/grok-bot/settings-and-notifications.md)
- Practical constraints: some websites block datacenter IPs or need CAPTCHAs or new logins, which the Bot hands to you. Desktop routing can help. Cloud egress IPs are shared across all Grok Bot customers. — [FAQ](https://docs.x.ai/grok-bot/faq.md); [Security](https://docs.x.ai/grok-bot/security.md)
- The email on a Cursor account cannot be changed. — [FAQ](https://docs.x.ai/grok-bot/faq.md)

### Inferences
- A solo founder can run the business from a phone day to day (approvals, chats, pausing routines) but needs a desktop for testing routines, recovering the computer and teaching tasks.
- Because cloud egress IPs are shared, sites that flag datacenter traffic (banks, some marketplaces) may need desktop routing or manual takeover.

### Gaps
- **Not published / not found**: a country or region availability list, regional restrictions, or language limits on voice.
- Date Android support became generally available was not found.
- Whether a waitlist still exists for any segment: the Enterprise waitlist from the launch post appears superseded by the dashboard enable switch, but no explicit retirement date was found.
