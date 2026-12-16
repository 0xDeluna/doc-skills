---
name: blast-radius
description: >-
  Find what a change could break outside the diff before it ships, and prove the
  safety fact by running real code instead of guessing. Use for "blast radius of
  X", "what could this break", or reviewing a diff you do not trust yet.
disable-model-invocation: true
---

# Blast radius

Find what a change can break outside the diff before it ships.

Listing callers is not the job. Any agent can grep callers in one second. Your job is finding breakage grep cannot see.

## Proof ladder

A writeup that sounds right is worthless. Find the one or two facts the change's safety depends on, push each as far down this ladder as is cheap, and state where it stopped:

1. **Claimed:** You said so. Worthless on its own.
2. **Cited:** You pointed at a real `file:line` or library source.
3. **Traced:** You walked the failure path step by step and showed it cannot reach.
4. **Ran code:** A small script or test called the real code and fails loud if wrong.
5. **Live repro:** Reproduced in the running app.

Step 4 is usually one small script that imports the app's exact library or function and tests the risky input.

## Steps

1. **Read the change.** Inspect the diff, PR, commits, and every symbol added, changed, or deleted, including behavior the diff does not spell out.
2. **Find the safety fact.** Most risky changes are safe because of one core fact (for example, "this call drops only expired cache rows"). Spend your time proving or disproving that fact, not listing vague maybes.
3. **Look where grep stops.**
   - Read the source of called libraries (check pinned versions and local patches).
   - Trace execution timing: microtasks, retries, unmount/teardown, locks, and background jobs.
   - Trace indirect contracts: API JSON shapes, DB columns, wire formats, feature flags, webhooks, and callers 2-3 hops downstream.
4. **Rate each risk honestly.** Separate confirmed risks from cleared items. Cite a real `file:line` (a search that finds nothing is still a fact). Never invent a caller or API.
5. **Prove the safety fact.** Run a real script or test against the actual code and capture its output. If you cannot run it, mark the fact **Unproven**.
6. **Subagents (ask first).** For a big or wide change, ask the user if they want a multi-model subagent review before spawning any subagents. Otherwise run solo.

## Structure the reply

Drop any section that adds nothing. Strip private keys or tokens before output leaves local chat.

- **Verdict & safety fact:** 1-2 short sentences naming the core safety fact, its proof level (`1`-`5`), and whether it is **Proven** or **Unproven**.
- **Flow visual (when helpful):** For multi-hop breakage (API, webhook, queue, lock), add a numbered sequence diagram or `flowchart` (max 6-8 boxes).
- **Risks table:** Columns `Risk`, `Location`, `Chance & cost`, `Proof / how to check`.
- **Cleared:** Short list of what you checked and why it is safe.
- **Before you merge:** The cheapest test or repro script (max 10 lines if pasted) and its real output.

## Writing and diagram rules

Write for a reader with dyslexia and ADHD.

- Use plain Simplified Technical English. One idea per sentence. Max 20 words per sentence.
- Use visual structure: headings, horizontal rules (`---`), tables, bold lead-ins, and short snippets.
- Skip filler, openers, and status narration.
- Number every step in sequence diagrams (`autonumber` in Mermaid; numbered circles in HTML/SVG).
- Never use UML jargon (`alt`, `opt`, `par`, `loop`). Write plain English headings.
- Keep the happy path straight top-to-bottom. Put failure paths in a separate box at the bottom (`rect` + `Note` in Mermaid) using low-alpha `rgba(..., 0.14)` tints so text stays readable in dark mode.
- Put real details on arrows: solid arrows for requests, dashed arrows for responses, exact HTTP method + endpoint path, and key payload fields.
- When `html_preview` is available and the failure chain is complex, prefer a styled HTML/SVG sequence diagram matching this layout.
