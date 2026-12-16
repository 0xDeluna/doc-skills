---
name: how
description: >-
  Use for "how does X work", code walkthroughs before changing something, and placement,
  ownership, or layering questions ("where should this live", "which package owns this",
  "is this the right layer"). Explains subsystem architecture, runtime flow, and mental
  models.
disable-model-invocation: true
---

# How

Explore the codebase directly to answer "how does X work?" questions. Give the reader a
clear mental model, not a file-by-file dump.

Do not spawn subagents. Keep this turn read-only.

## 1. Scope and explore

If the scope is ambiguous, state your interpretation in one line and explore.

Read the real code. Names are hints, not facts. Trace:

1. **Trigger:** What starts the flow (UI action, API call, webhook, job).
2. **Flow:** Follow each call and the data passed between steps.
3. **Core types and state:** Where state lives and what changes it.
4. **Boundaries:** External APIs, databases, queues, or other modules.
5. **Surprises:** Sharp edges, side effects, or code that looks different from what it
   does.

Never guess a missing link. Record anything you cannot trace under **Gotchas & gaps**.

## 2. Structure the reply

Drop any section that adds nothing.

- **Direct answer:** 1-2 short sentences summarizing how it works (or where the code
  should live).
- **Diagram:** Prefer a diagram over prose.
  - Multi-step flow (API calls, payments, webhooks, auth, refunds, queues): sequence
    diagram.
  - Architecture, ownership, or state machine: `flowchart` (max 6-8 boxes).
- **Key parts:** Compact table of files/components and what each owns.
- **Key snippets:** Short code or pseudocode for non-obvious steps (max 10 lines each).
  Start each snippet with a repo-relative path comment, e.g. `// src/orders/bkash.ts` or
  `// src/orders/bkash.ts (pseudocode)`. Use `// ...` for cut lines.
- **Gotchas & gaps:** Sharp edges, blast radius, and anything not traced.

## 3. Writing and diagram rules

Write for a reader with dyslexia and ADHD.

- Use plain Simplified Technical English. One idea per sentence. Max 20 words per
  sentence.
- Use active voice and name concrete actors (`OrderService` calls `BkashClient.execute()`,
  not "the service delegates").
- Use visual structure: headings, horizontal rules (`---`), tables, bold lead-ins, and
  short snippets.
- Skip filler, openers, and status narration.
- Number every step in sequence diagrams (`autonumber` in Mermaid; numbered circles in
  HTML/SVG).
- Never use UML jargon (`alt`, `opt`, `par`, `loop`). Write plain English headings ("If
  Execute Payment has no response").
- Keep the happy path straight top-to-bottom. Put error and retry branches in a separate
  box at the bottom (`rect` + `Note` in Mermaid).
- In Mermaid `rect` blocks, use low-alpha `rgba(..., 0.14)` tints (never opaque `rgb(...)`
  fills) so text stays readable in dark mode.
- Put real details on arrows: solid arrows for requests, dashed arrows for responses,
  exact HTTP method + endpoint path, and key payload fields.
- Split complex flows into separate focused diagrams (e.g., checkout and refund
  separately).
- When `html_preview` is available and a flow is complex, prefer a styled HTML/SVG
  sequence diagram matching this layout.
