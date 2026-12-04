# Personal Finance Skills

Free, open-source [Agent Skills](https://agentskills.io/specification.md) for personal budgeting and debt payoff planning, with a deterministic Python engine — the numbers are computed, not guessed. Built by [Hunter Vault](https://huntervault.app). MIT licensed.

> Educational tooling only — not financial advice. Your figures stay on your machine: no network calls, no telemetry, no accounts.

## Start here

- New? Install one skill: [[Personal Finance Guide|Personal-Finance-Guide]]. It classifies any money question and walks you through the right playbook.
- Know what you need? Pick from the [[Skills Catalog|Skills-Catalog]].
- Chatting on a surface without Skills support? Use the [[ChatGPT Setup|ChatGPT-Setup]] prompt kits instead.

## How it works

Three ways to work, your choice every time:

1. **Stateless** — facts live in the chat only. Nothing is saved.
2. **Portable ledger** — a `my-finances/` workspace of JSON/CSV files you own. Record, reconcile, import statements, monthly reports. See [[Saving and Ledger|Saving-and-Ledger]].
3. **Connected (optional)** — link Hunter Vault data over MCP for synced budgets, debts, goals, and bills. Never required. See [[Hunter Vault Connection|Hunter-Vault-Connection]].

Every number flows through `finance_core`: fixed formulas, `Decimal` precision, declared assumptions, honest failure states. The model explains; the engine computes. See [[Concepts and Math|Concepts-and-Math]].

## Wiki map

- [[Installation]]
- [[Skills Catalog|Skills-Catalog]]
- [[Personal Finance Guide|Personal-Finance-Guide]]
- [[Saving and Ledger|Saving-and-Ledger]]
- [[Hunter Vault Connection|Hunter-Vault-Connection]]
- [[ChatGPT Setup|ChatGPT-Setup]]
- [[Concepts and Math|Concepts-and-Math]]
- [[FAQ]]
- [[For Developers|For-Developers]]
