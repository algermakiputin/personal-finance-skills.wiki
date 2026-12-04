# Concepts and Math

LLMs are fluent but sloppy with arithmetic — a wrong interest total looks exactly like a right one. So the model plans and explains while `finance_core` computes: fixed formulas, `Decimal` precision, declared assumptions, honest failure states.

## Core formulas

- `cash_flow = total_income − total_expenses` (normalized to a common period; monthly = amount × periods-per-year / 12).
- `savings_rate = savings / income`.
- `DTI = monthly debt payments / gross monthly income`.
- `emergency_coverage = emergency savings / monthly essentials` (in months).
- `safe_to_spend = income − committed − savings target − upcoming bills` (floored at 0; unarrived income never counts).
- `true_cost = price + tax + fees`; affordable when safe-to-spend covers it.
- `months_to_goal = (goal − current) / monthly contribution`, rounded up, no interest assumed.

## Budget systems

- **50/30/20**: needs 50%, wants 30%, savings 20% of take-home pay.
- **Zero-based**: every dollar assigned; income − plan = 0.
- **Envelopes**: hard per-category caps with carry/reset/cap rollover rules; overspend requires reallocation, never silent overdraft.
- **Pay-yourself-first**: fixed savings transfer on payday, remainder is spendable.

## Debt payoff

- **Snowball**: smallest balance first. **Avalanche**: highest APR first (fixed order).
- Monthly interest = balance × APR / 12 (APR as a fraction: 19.99% → 0.1999). Budget = sum of minimums + extra, held constant.
- If any payment is at or below its monthly interest, the engine reports NON-AMORTIZING with no payoff date instead of inventing one. A missing APR is never assumed to be zero — the skill always asks.

## Guidance bands (rough, not advice)

- Savings rate: strong ≥ 20%, building ≥ 10%, starting ≥ 3%.
- DTI: low ≤ 20%, manageable ≤ 36%, high above.
- Emergency coverage: resilient ≥ 6 months, covered ≥ 3, starter ≥ 1.
- Emergency tiers: 1 month starter, 3 covered, 6 resilient — of essential spending, not income.
