# 07 — Save a reviewed process as a skill

Do this only **after** you've run a small real task and corrected its output.
A **skill** is the reusable method, and it's shared across all your Bots.
A **routine** schedules the method for one owning Bot (see [`08`](08-routine-request.md)).

## Save it

```text
Save the process we just used as a skill called "{{SKILL NAME}}".
Include my corrections from this conversation. Structure it as:

1. WHEN TO USE IT: the trigger or situation, and when NOT to use it
2. REQUIRED INPUTS AND ACCESS: documents, apps, and logins it needs
3. STEPS: in order, including the corrections I made
4. VALIDATION: the acceptance check, item by item
5. OUTPUT: format, where to save it, and what to post back in chat
6. APPROVAL BOUNDARY: what requires my approval ({{e.g. any external send, any publish}})
7. FAILURE HANDLING: what to do if a source is missing, stale (older than {{N}} days),
   or the brief has "unknown" in a required field. Default: stop, mark blocked, and report.

Give it a clear description so you and my other Bots can tell when it applies.
Then show me the saved skill.
```

## Test it before you schedule it
1. **A different input:** "Run the {{SKILL NAME}} skill on {{second real input}}."
2. **A missing source:** "Run {{SKILL NAME}}, but pretend the offer doc isn't reachable. What do you do?"
3. **An incomplete brief:** run it with a `unknown` field the skill needs. It should stop and report, not guess.

Use a skill by **asking for it by name**. Use `@` to mention Bots, groups, routines, and apps.
If a Bot can't find a private skill: **Connect apps** → the connected count → **Private skills** → turn it on for that Bot.
