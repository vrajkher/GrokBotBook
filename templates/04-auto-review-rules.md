# 04 — Auto-review rules

Path: **Settings → General → Auto-review → Custom rules**

Auto-review is **on by default**. Keep it on: turning it off also disables every custom rule.

- **Ask first** rules always stop a matching action and ask you.
- **Allow automatically** rules let a matching action go ahead only when the reviewer finds no other reason to stop.
- When rules conflict, **Ask first wins**.
- Auto-review is model-based. It doesn't check every side effect (memory writes and most settings changes, for example).
  Pair it with narrowly scoped app access and explicit boundaries in each request.

Keep rules **narrow and tied to a known action**. Avoid broad rules like "allow everything in the browser".

## Ask first: start with these

```text
Ask first before sending any email, message, or DM to anyone outside my account
Ask first before posting, publishing, or scheduling content on any public channel
Ask first before editing my website, store listing, or public profiles
Ask first before any payment, purchase, refund, checkout, or subscription change
Ask first before deleting any file, document, record, or email
Ask first before creating an account or accepting terms on any website
Ask first before sharing a document or changing its sharing permissions
Ask first before creating, editing, or deleting a routine or event trigger
Ask first before adding or connecting any app, connector, or MCP server
```

The last rule is our suggestion, not an official one: a Bot can add an MCP server, and every Bot can then use it.

## Allow automatically: add only once you trust the pattern

```text
Allow automatically when reading (not editing) documents in {{FOLDER NAME}}
Allow automatically when editing the work board at {{BOARD LINK}}
Allow automatically when creating new draft documents in {{DRAFTS FOLDER}}
```

## Limits and approval cards
- Up to **20 Ask first** and **20 Allow automatically** rules, each up to 1,000 characters.
- On an approval card, prefer **Allow once**. **Always allow** saves a new Allow rule, and once you have 20,
  it silently replaces the oldest one.
- Cards raised by background work (routines) **expire after 30 minutes**. Cards from a chat you're in wait until you answer.
  Have routines mark items "awaiting approval" on the board instead (see [`08`](08-routine-request.md)).

## Related settings
- **Local computer:** Settings → Computer → Your computer → Execution on this computer → **Never allow**,
  unless a task needs your local files. Otherwise use **Ask every time**.
- **Vault:** a card saved in Vault fills at checkout *without a separate approval each time*.
  If you want to approve every payment, don't save the card.
- When you add a new Bot role, review which apps are connected. All Bots share one computer, its files, its browser sessions, and its Vault.
  **Separate Bots are not a security boundary.**
- Freelancers with several clients: keep client credentials apart by using a separate Cursor user per client, not a separate Bot.
