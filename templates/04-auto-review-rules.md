# 04 — Auto-review rules

Path: **Settings → General → Auto-review → Custom rules**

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
```

## Allow automatically: add only once you trust the pattern

```text
Allow automatically when reading (not editing) documents in {{FOLDER NAME}}
Allow automatically when editing the work board at {{BOARD LINK}}
Allow automatically when creating new draft documents in {{DRAFTS FOLDER}}
```

## Related settings
- **Local computer:** Settings → Computer → Your computer → Execution on this computer → **Never allow**,
  unless a task needs your local files. Otherwise use **Ask every time**.
- **Vault:** a card saved in Vault fills at checkout *without a separate approval each time*.
  If you want to approve every payment, don't save the card.
- When you add a new Bot role, review which apps are connected. All Bots share one computer, its files, and its browser sessions.
