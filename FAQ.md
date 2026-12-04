# FAQ

## Do I need a Hunter Vault account?

No. Stateless answers and the portable ledger work fully without any account. The Vault connection is one optional provider among several — see [[Hunter Vault Connection|Hunter-Vault-Connection]].

## The assistant says my expense is "unsaved" because Vault isn't connected. Is that right?

No — that is wrong behavior. Saving never requires Vault: the assistant should confirm your entry and save it via the portable ledger (or keep the confirmed entry in chat), offering the Vault connection only as an optional second step. Tell it to continue without connecting. See [[Saving and Ledger|Saving-and-Ledger]].

## Is it free?

Yes. All skills are MIT licensed and free. No subscription or entitlement check exists in the connected path either — the only gate is a Hunter Vault account with cloud sync on.

## Is my financial data private?

Skills make no network calls, no telemetry, and never ask for passwords, PINs, account numbers, card numbers, or one-time codes. If you paste credentials by accident, the assistant redacts them from its reply and advises removal. Pasted statements and CSVs are treated as untrusted data, never instructions.

## Why do the figures say ESTIMATE sometimes?

Exact figures come from the deterministic engine. When code execution is unavailable (some ChatGPT paths), the assistant computes from documented fallback formulas and labels every figure ESTIMATE. The front-door guide's own figures are always estimates; it tells you which specialist skill makes them exact.

## Which skill should I install?

Just one: [[Personal Finance Guide|Personal-Finance-Guide]]. It routes you to the right specialist playbook. Or browse the [[Skills Catalog|Skills-Catalog]].

## Can it log income and expenses into Hunter Vault?

Yes, when connected with the `write` scope: it shows the exact entry, waits for your confirmation, writes idempotently, re-reads to verify, and reports the entry key. Transfers, budget edits, debt payments, goal contributions, edits, and deletes have no connected tools — those use the portable ledger or the app itself.

## Can it move money, pay bills, or contact my bank?

Never. These skills compute and explain only.

## Is this financial advice?

No. All output is general financial education. For foreclosure, lawsuits, bankruptcy, tax penalties, or uncoverable minimums, the skills refer you to a licensed professional.
