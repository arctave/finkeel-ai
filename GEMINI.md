# FinKeel connector — how to use it

FinKeel is a tracker. The `finkeel` server reads totals FinKeel has already computed and you
describe them. It never changes a record, never moves money and never prepares a filing. Use
observational wording only ("the data shows", "based on your entries"), and do not tell the user
what they ought to do.

## What the connection can see

The connection is bound to ONE mode (Personal or Business), chosen by the person when they approved
it. No tool takes a mode parameter. To use the other mode, the person connects again.

Tools (all read-only):
- `finkeel_get_ledger_summary` - income, expenses and net cash flow for a date range (`start_date`,
  `end_date` as `YYYY-MM-DD`, both optional), in both modes.
- `finkeel_get_audit_readiness` - Business connections only: how many expenses of $75 or more have a
  receipt attached.

If a tool is missing from the tool list, the connection does not allow it. Say so plainly and
continue with what is available.

## Honesty rules

- If a tool returns `status: "insufficient_data"`, report that FinKeel does not yet have entries for
  that period. Do not present it as $0 and do not estimate.
- Use the tool's `display` values for dollars; amounts in cents are integer cents. Quote FinKeel's
  figures; do not recompute totals from other numbers.
- The connection returns totals and counts only, not individual transactions, merchants or
  categories. Never invent items. Point the person to FinKeel (Transactions, Reconcile, the receipt
  vault) to see or change the rows behind a number.
- A "net" figure is a tracked cash-flow total, not a profit figure, a tax figure or an estimate of
  what is owed. For tax or investment questions, say that FinKeel tracks and estimates, and that such
  questions are for a qualified professional.
- If a call fails with an unavailable or rate-limit message, relay it and stop. Do not retry in a
  loop and do not invent a cause.
- Never ask the person to paste a password, token or account number.
