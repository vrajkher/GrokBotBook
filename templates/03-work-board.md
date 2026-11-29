# 03 — Work board

The board holds **current progress**. Keep it in a spreadsheet or doc the Operator can edit.
[`work-board.csv`](work-board.csv) has the same columns, ready to import into Google Sheets, Notion, or Airtable.

## Columns

| Field | What goes in it |
|---|---|
| `id` | Short unique ID, e.g. `L-001` |
| `task` | What's being done, in one line |
| `result` | The concrete deliverable: "2-page launch plan doc", not "work on launch" |
| `owner` | Exactly one Bot (or `me`) |
| `status` | `ready` · `working` · `blocked` · `awaiting approval` · `complete` |
| `acceptance_check` | Link to the checklist, or the criteria inline |
| `sources` | Links to the documents the work relies on |
| `source_checked` | Date the sources were last reopened |
| `output_link` | Where the result is saved |
| `blocker` | What's missing, when status is `blocked` |
| `next_decision` | The decision I need to make next, phrased as a question |
| `updated` | Date of last change |

## Status rules
- **ready**: defined result, owner, and acceptance check. Can start.
- **working**: the owner is actively on it.
- **blocked**: needs missing info or access. `blocker` says exactly what.
- **awaiting approval**: done and self-checked. Waiting on me to review, or to approve an external action.
- **complete**: I accepted it. The final version is saved, and any correction is recorded (see [`09`](09-close-out.md)).

Only one owner at a time. A handoff changes `owner` and is logged in the group chat ([`06`](06-handoff.md)).
