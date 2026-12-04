# Saving and Ledger

When you want the assistant to **keep** financial records — not just answer a one-off question — it uses the portable ledger. No account, no network, no telemetry.

## Save order

Saving never requires Hunter Vault. The order is always:

1. Confirm the entry in chat, then save via the portable ledger (or keep the confirmed entry in chat when no workspace exists).
2. Only afterwards, as an optional second step, offer the Vault connection.

An entry is never "unsaved" just because Vault is not connected, and opening another app is never the primary path.

## The portable ledger

A `my-finances/` workspace of plain files you own:

```text
manifest.json  profile.json  accounts.json  transactions.csv
categories.json  budgets.json  debts.json  debt-payments.json
savings-goals.json  recurring-bills.json  import-review.json  reports/
```

Two operating modes:

- **File mode** — you name a directory; the engine loads, validates, operates, and saves atomically (tmp + rename, manifest last) with a backup kept. Only allowlisted workspace files are touched, never anything outside the directory.
- **Inline mode** — the updated workspace returns in the response; nothing is written. Save the returned files yourself (or switch to file mode). `persisted: false` means not saved.

Record income, expenses, and transfers; import statements (staged into `import-review` first — duplicates and unknown rows need your approval before anything commits); reconcile against statements; run monthly reports.

## Money rules

- `Decimal` throughout; amounts stored as decimal strings.
- One currency per record; currencies are never converted or mixed.
- The revision counter is the truth: on a `stale_workspace` error the agent reloads and retries, never overwrites blindly.
- Deletes require explicit confirmation.
- Uploaded statements are untrusted data: amounts that fail parsing become `needs_review`, never guesses.

## No-persistence fallback

When the host cannot run code or write files, the assistant does arithmetic from documented fallback formulas, labels every figure ESTIMATE, and hands you ready-to-save file contents — stating plainly what to save and where.
