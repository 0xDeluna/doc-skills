---
name: why
description: >-
  Use for "why does X work this way", "why we picked Y", design rationale, regressions,
  postmortems, or data-backed thresholds. Returns a cited read on decisions, tradeoffs,
  and what the record leaves unanswered.
disable-model-invocation: true
---

# Why

Answer from the record, not just the current code. Give the reader the real reason behind
a decision, backed by history.

Do not spawn subagents. Keep this turn read-only.

## 1. Check the record

If the target is ambiguous, state your interpretation in one line and search.

Check sources in order:

1. **Git history:** `git log -S`, `git log -L`, `git blame`, and commit messages that
   introduced or changed the target.
2. **PRs and issues:** Linked PR descriptions, review threads, and bug reports when
   available.
3. **Repo docs and tests:** ADRs, design docs, comments, and regression tests.
4. **Surrounding code:** Only to connect the trail when history is thin.

Label every claim honestly:

- **Record:** Directly stated in a commit, PR, issue, doc, or test. Cite the SHA, PR
  number, or `file:line`.
- **Inferred:** Your reading of the code or history. Mark it explicitly as an inference.
- **Unknown:** The record does not say. State the gap plainly.

## 2. Structure the reply

Drop any section that adds nothing.

- **Direct answer:** 1-2 short sentences giving the main reason (or stating that the
  record does not answer it).
- **Decision trail:** Compact table with columns `Source`, `Change`, and `Stated reason`.
- **Visual (when helpful):** For a multi-step incident, regression chain, or workflow
  cause, add a sequence diagram or compact `flowchart` (max 6-8 boxes).
- **Tradeoffs:** Compact table comparing what was chosen vs. rejected, if the record names
  alternatives.
- **Key snippet:** One short code or diff snippet (max 10 lines, with file path or commit
  SHA comment) only if it clarifies the reason at a glance.
- **Gaps & risks:** What the record leaves unanswered, which points are inferred, and what
  could break if you change this now.

## 3. Writing and diagram rules

Write for a reader with dyslexia and ADHD.

- Use plain Simplified Technical English. One idea per sentence. Max 20 words per
  sentence.
- Use active voice and quote or paraphrase concrete authors and commits.
- Use visual structure: headings, horizontal rules (`---`), tables, bold lead-ins, and
  short snippets.
- Skip filler, openers, and status narration.
- For sequence diagrams, number every step (`autonumber` in Mermaid; numbered circles in
  HTML/SVG) and put real details on arrows (solid = request, dashed = response).
- Never use UML jargon (`alt`, `opt`, `par`, `loop`). Write plain English headings.
- Put error, fallback, or regression branches in a separate box at the bottom (`rect` +
  `Note` in Mermaid) using low-alpha `rgba(..., 0.14)` tints so text stays readable in
  dark mode.
- When `html_preview` is available and a causal flow is complex, prefer a styled HTML/SVG
  sequence diagram matching this layout.
