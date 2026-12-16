---
name: verify-logic
description: >-
  Logically verify risky state machines, concurrency, retries, locks, rate
  limits, payments, or ledger invariants using TLA+ (TLC) or property checks.
  Use when unit tests cannot cover every timing order or edge case.
disable-model-invocation: true
---

# Verify logic

Prove that critical rules hold across every timing order, retry, timeout, and crash within stated bounds.

Do not spawn subagents unless the user asks.

## When to run

Run this skill when a change touches:

- Payments, refunds, ledgers, or money math.
- Distributed locks, idempotency keys, retries, or timeouts.
- Rate limits, token refresh windows, or webhook ordering.
- Multi-step state machines where two actors can race.

Skip for pure UI, copy, styling, or simple CRUD.

## 1. Name the rules first

Write 1-3 invariants in plain English before modeling anything. Example:

- _"A payment is never refunded for more than its paid amount."_
- _"Token grant is never called more than twice per hour."_

Never weaken a rule to make a check pass.

## 2. Pick the cheapest real prover

- **TLA+ via `tlc`** (`~/.local/bin/tlc -config Model.cfg Model.tla`): default for races, retries, timeouts, locks, and state ordering.
- **Property test (`fast-check`) or focused script**: faster for pure math, ledger rounding, or parser edge cases with no concurrency.

## 3. Model and verify (TLA+ path)

Work in a scratch folder outside the repo (for example `/tmp/verify-logic-<slug>/`) so `.tla`, `.cfg`, and TLC `states/` folders stay out of git unless the user asks to commit them.

1. **Map model to code:** Every action in `Next` must match a real step and cite its `file:line`. Keep bounds small (for example 2 concurrent actors, 1 timeout/retry) so TLC finishes in seconds.
2. **Prove the check can fail:** Temporarily break the rule in the model (remove a lock or guard), run `tlc`, and confirm TLC reports an invariant violation. A check never seen failing proves nothing.
3. **Run the real model:** Restore the real logic and run `tlc -config Model.cfg Model.tla`.
4. **Replay every bug on real code:** If TLC finds a counterexample, write a failing unit or integration test that replays those exact steps against real code. If real code does not break, fix the model until it matches the code.

## 4. Structure the reply

Write for a reader with dyslexia and ADHD. Plain Simplified Technical English (max 20 words per sentence). Never dump raw TLA+ code or raw TLC logs in chat unless asked.

- **Verdict:** **Safe under bounds** or **Bug found**, plus the number of distinct states TLC checked.
- **Rules checked:** Compact table with columns `Rule`, `Code anchor`, `Result`.
- **Bug trace (if any):** Numbered Mermaid `sequenceDiagram` in plain English (`autonumber`, no `alt`/`opt`/`loop`, dark-mode `rgba(..., 0.14)` boxes) showing the shortest path to the bug.
- **Bounds & gaps:** List every bound (actors, retries, clock steps) and every real-world factor not modeled (network partitions, external provider drift, DB isolation level).
