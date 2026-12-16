---
name: grill-me
description: >-
  Interview the user relentlessly about a plan, feature, or design until every
  decision branch is resolved. Explores the codebase first so you never answer
  questions the code already answers. Use for /grill-me.
disable-model-invocation: true
---

# Grill me

Interview the user about their plan or design until every branch of the decision tree is resolved and you both share the same mental model.

Do not write code or spawn subagents during this interview.

## 1. Check the codebase first

Before asking any question, read the relevant files, schemas, routes, and repo docs.

- Never ask a question that the codebase already answers.
- Bring concrete facts from the code into your questions (existing tables, states, flows, or constraints).

## 2. Interview rules

Walk down every branch of the decision tree: happy path, edge cases, failure/retry behavior, roles and permissions, migrations, rollback, and scope boundaries.

- **One question at a time** (at most two if tightly coupled). Never dump a list of 8-10 questions.
- **Always give your recommended answer** with a 1-sentence reason and tradeoff.
- Use multiple-choice options when a decision has clear forks (use the `ask_question` tool when available, with `(Recommended)` first).
- Use a small Mermaid `flowchart` (max 6-8 boxes) or numbered `sequenceDiagram` (no `alt`/`opt`/`loop`, dark-mode `rgba(..., 0.14)` boxes) whenever a visual makes a fork faster to grasp.
- Keep pushing gently on vague answers (_"handle errors gracefully"_, _"support both later"_) until the behavior is concrete or explicitly deferred.

## 3. Writing style

Write for a reader with dyslexia and ADHD.

- Plain Simplified Technical English. One idea per sentence. Max 20 words per sentence.
- Use headings, horizontal rules (`---`), bold lead-ins, and short tables.
- Skip filler, praise, and openers.

## 4. Wrap up

Stop interviewing once every major branch is decided (or when the user says to stop). End with a compact alignment brief:

- **Decisions table:** Columns `Topic`, `Decision`, `Why / tradeoff`.
- **Flow visual (when helpful):** Small diagram of the agreed flow.
- **Out of scope:** Items explicitly deferred.
- **Risks & open assumptions:** Anything still unverified before implementation.
