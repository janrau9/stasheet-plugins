---
name: weekly-review
description: Summarise what changed in the user's Stasheet sheets this week, across every AI app that wrote to them. Use when the user asks for a weekly review, "what did I log this week", or what another app changed.
---

# Weekly review

1. `read` with `include: ["changes"]` for the last 7 days.
2. Group the changes by sheet: rows added, changed and deleted, and which app made them.
3. Point out what needs action: invoices still unpaid past their due date, tasks still open, anything the user asked to follow up.
4. Keep it short: one line per sheet, then the action list.

Quote counts and values from the rows you read; never estimate. If a change looks wrong, offer to undo its batch (see the stasheet skill) and wait for the user to agree.
