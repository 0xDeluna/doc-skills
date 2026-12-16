---
name: guardrail
description: >-
  Find mistakes agents keep repeating in this repo and make each one impossible
  through architecture, types, lints, or tests instead of more prose. Prove each
  check fails on a real past mistake. Use for /guardrail.
disable-model-invocation: true
---

# Guardrail

When agents repeat the same mistake in this repo, change the repo structure so the next agent cannot make it.

Assume every agent reads only the files it opens, copies the nearest example, and takes the shortest path that compiles. Make the easiest path the right path.

Do not spawn subagents unless the user asks.

## 1. Find repeat mistake classes

Inspect recent commits, reverts, PR review comments, agent rules, and workaround comments. Group recurring issues into classes. A class counts once it has happened at least twice.

## 2. Enforce at the highest level that works

Move down this ladder only when the higher level cannot prevent the bug:

1. **Architecture:** Give each piece of state one owner and each task one supported way. Hide internals so wrong imports fail. Replace hand-synced lists with one source of truth. Delete legacy patterns agents might copy.
2. **Types or lint:** Make the bad state fail to compile. If it still compiles, add a lint or CI rule whose error message names the exact replacement file, type, or function. For legacy violations, fail only on new occurrences.
3. **Behavior test:** Add or tighten a test that fails when the real behavior breaks and stays green on internal refactors.
4. **Docs or rules (last resort):** Write prose rules only for judgment calls no tool can check.

## 3. Fix and prove

Fix the highest-frequency classes first (keep each class clean and self-contained).

- Prove every new type, lint, or test **fails on a real past mistake** before passing on the fixed code.
- Ensure the same check runs locally and in CI.
- Any exception must sit on the offending line with a reason, an expiry date, and human approval.
- Keep a compact enforcement table in the repo's agent rule file pairing each rule with what enforces it. Delete any prose rule once code makes the mistake impossible.

## 4. Report

Write for a reader with dyslexia and ADHD. Plain Simplified Technical English (max 20 words per sentence). Skip filler and passing routine check chatter.

- **Direct summary:** How many repeat classes were fixed and enforced.
- **Enforcement table:** Columns `Mistake class`, `Past evidence`, `Level picked`, `Why not higher`, `Proof it fails`.
- **Risks & gaps:** Unfixed classes, legacy exceptions, or checks not yet wired into CI.
