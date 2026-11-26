---
name: monthly-close
description: Walk through a month's close using the read-only FinKeel connection - income, expenses and net cash flow for one calendar month, compared with the month before, plus receipt coverage for Business connections. Use when the user asks to close the month, review last month, or summarize a month in FinKeel.
---

# Monthly close walkthrough (read-only)

FinKeel is a tracker. This walkthrough reads totals FinKeel has already computed and describes them. It never changes a record, never moves money and never prepares a filing. Use observational wording only ("the data shows", "based on your entries"), and do not tell the user what they ought to do.

## What this connection can see

The FinKeel connection is bound to ONE mode (Personal or Business), chosen by the person when they approved it. You cannot switch modes and you must not ask for a mode parameter; none exists. If the user wants the other mode, they connect FinKeel again and approve that mode.

Tools (all read-only):
- `finkeel_get_ledger_summary` - income, expenses and net cash flow for a date range, in both modes.
- `finkeel_get_audit_readiness` - Business connections only: how many expenses of $75 or more have a receipt attached.

If a tool is missing from the tool list, the connection does not allow it (for example, the receipt tool on a Personal connection). Say so plainly and continue with what is available. Do not guess at a figure.

## Steps

1. **Pick the month.** Use the month the user names. If they name none, use the last full calendar month before today and say which month you chose. Work out its first and last day as `YYYY-MM-DD`.
2. **Read the month.** Call `finkeel_get_ledger_summary` with `start_date` and `end_date` for that month.
3. **Read the month before.** Call it again for the previous calendar month so the two can be set side by side.
4. **Business connections only.** Call `finkeel_get_audit_readiness` and report the counts it returns.
5. **Describe, side by side.** Show income, expenses and net for each month using the tool's `display` values, and the change between them. Quote FinKeel's figures; do not recompute totals from other numbers.
6. **Say what is not covered.** This connection returns totals, not individual transactions, so you cannot name which entries make up a change. Point the user to FinKeel (Transactions and Reconcile) to look at the rows behind a number.

## Honesty rules

- If a tool returns `status: "insufficient_data"`, report that FinKeel does not yet have entries for that period. Do not present it as $0, and do not estimate.
- Amounts the tool returns in cents are integer cents; use its `display` values for dollars.
- A "net" figure is a tracked cash-flow total. It is not a profit figure, a tax figure or an estimate of what is owed.
- If asked about taxes, investments or what to do with the numbers, say that FinKeel tracks and estimates, and that questions like these are for a qualified professional. Offer to describe what the data shows instead.
- If a call fails with an unavailable or rate-limit message, relay that message and stop. Do not retry in a loop and do not invent a cause.
- Never ask the user to paste a password, token or account number.
