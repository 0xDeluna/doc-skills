---
name: interrogate
description: >-
  Run an adversarial multi-model review to break a change or design. Only
  findings proven by a real command survive. Ask the user which models to use
  before spawning adversaries. Use for /interrogate, "adversarial review",
  "stress test this code", or "try to break this".
disable-model-invocation: true
---

# Interrogate

Send multiple models to break a change or design. Keep only findings proven by running real code or commands. Report findings only; do not apply fixes.

## 1. Frame scope and intent

1. **Scope:** Use the files, PR, or design the user names. Otherwise use the current branch diff from its merge base with the default branch, including uncommitted changes.
2. **Intent:** Restate in 1-2 short sentences what the change is supposed to do, based on the user's message, commits, and PR description. Ask the user if the intent is unclear.
3. **Ask the user which models to use:** Never hardcode models. If running in T3 Code, check `orchestrator_capabilities` to see available providers, then ask the user which 2-3 models they want as adversaries.
4. **Isolation:** Keep adversary repro scripts in scratch directories (`/tmp/interrogate-<slug>/adv-<n>/`) by default. Ask the user before creating git worktrees (`isolation: "worktree"`).

## 2. Fan out adversaries

Launch the chosen models in parallel with the scope, the restated intent, their scratch directory, and this brief:

> Break this change. Prove every finding by running a real command against the real code (a failing test, repro script, or command output showing wrong behavior). For a design or plan, probe the current codebase or run a small prototype. Write any scratch script only inside your assigned scratch directory and do not edit tracked files. For each finding, report: title, exact command, observed output, and what the intent requires. Leave out anything you did not run, including style nits, naming opinions, or speculative risks. "No findings" is a valid result.

If an adversary fails or produces no output, continue with the rest and note the dropout.

## 3. Re-verify every finding

Do not trust an adversary's report blindly. For every finding returned:

1. Re-run its exact command yourself.
2. **Keep** the finding only if the command reproduces the failure and the failure actually breaks the stated intent.
3. **Drop** any finding that does not reproduce, relies on speculation, or is a style/naming opinion.
4. Merge duplicate findings that share one root cause and credit every model that found it.

## 4. Report

Write for a reader with dyslexia and ADHD. Plain Simplified Technical English (one idea per sentence, max 20 words). Skip filler and passing routine check chatter.

- **Verdict:** Number of verified findings (or _"No verified findings"_).
- **Intent:** 1-2 short sentences stating the goal tested against.
- **Verified findings table:** Columns `Finding`, `Found by`, `Exact command`, `Observed vs. expected`.
- **Failure flow (when helpful):** For multi-step bugs (API, webhook, retry, race), show a numbered Mermaid `sequenceDiagram` (no `alt`/`opt`/`loop`, dark-mode `rgba(..., 0.14)` boxes).
- **Dropped findings table:** Columns `Model`, `Dropped`, `Reason` (unrun guess, failed to reproduce, style nit, outside intent).
- **Risks & gaps:** Model dropouts, paths that could not be executed locally, and anything not tested.
