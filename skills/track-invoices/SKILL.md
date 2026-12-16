---
name: track-invoices
description: Set up and keep a clients and invoices tracker in Stasheet by just talking. Use when a freelancer, consultant or coach wants to log invoices, see who owes them money, or prepare for tax time.
---

# Track clients and invoices in Stasheet

## First time

1. `read` with `include: ["schema"]`. If a clients or invoices sheet already exists, use it and skip to "Every day".
2. Propose two sheets with `change_sheet`, in a `work` folder:
   - **clients**: name (text, required, unique), email (text), notes (text).
   - **invoices**: number (text, required, unique), client (reference to clients, required), amount (money, required), issued (date), due (date), status (choice: draft, sent, paid, overdue).
3. Show the proposal in plain words and create the sheets only after the user agrees. Ask which currency they invoice in, and set it on the amount column.

## Every day

- "Log €420 from Anna, invoice 12": one `write` that adds the client if new and the invoice. Mention the `batch_id`.
- "Anna paid invoice 12": update its status to paid.
- "Who owes me money?": `read` invoices where status is sent or overdue, and give the total per currency. Never add amounts in different currencies together.
- "What did I invoice this quarter?": `read` invoices with issued in the quarter; the answer comes from the rows, never from memory.

## Mistakes

Undo through Stasheet's change log (see the stasheet skill), never by editing rows by hand.
