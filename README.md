# Skills

This is my skills repo. Each skill lives in `skills/<name>/SKILL.md`.

## Quick pick by stage

```mermaid
flowchart LR
  A["1. Understand: how, why, teach"] --> B["2. Design: dig-deeper, architect, arena"]
  B --> C["3. Code: code-comments, simplify-code"]
  C --> D["4. Review: code-reviewer, blast-radius"]
  D --> E["5. Verify: verify-ui, verify-logic"]
```

## 1. Understand & explore

Use when learning an existing area before changing it.

| Skill                            | Invocation | Origin / inspiration                         | When to use                                                                   |
| -------------------------------- | ---------- | -------------------------------------------- | ----------------------------------------------------------------------------- |
| [`how`](skills/how/SKILL.md)     | Manual     | poteto / Cursor team & Matt Pocock (adapted) | Trace how a subsystem works now, or decide where new code belongs.            |
| [`why`](skills/why/SKILL.md)     | Manual     | poteto / Cursor team & Matt Pocock (adapted) | Find why code is shaped this way from git history, PRs, and docs.             |
| [`teach`](skills/teach/SKILL.md) | Manual     | poteto / Cursor team                         | Explain what a subsystem is, how it works, and why, in one plain walkthrough. |

## 2. Frame & design (before coding)

Use before writing code on non-trivial or unclear tasks.

| Skill                                                    | Invocation | Origin / inspiration           | When to use                                                                                                                     |
| -------------------------------------------------------- | ---------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| [`in-your-own-words`](skills/in-your-own-words/SKILL.md) | Manual     | poteto / Cursor team           | Check that the agent understood your goal before it starts.                                                                     |
| [`grill-me`](skills/grill-me/SKILL.md)                   | Manual     | Matt Pocock (adapted)          | Relentlessly interview you one question at a time until every design branch is resolved.                                        |
| [`dig-deeper`](skills/dig-deeper/SKILL.md)               | Manual     | poteto / Cursor team (adapted) | Rewrite a prompt deeper (not bigger) before running a big task.                                                                 |
| [`expert-terms`](skills/expert-terms/SKILL.md)           | Manual     | poteto / Cursor team (adapted) | Find real expert terms from neighboring fields and rewrite your problem with them.                                              |
| [`architect`](skills/architect/SKILL.md)                 | Manual     | poteto / Cursor team           | Sketch types, signatures, and module boundaries before touching code.                                                           |
| [`arena`](skills/arena/SKILL.md)                         | Manual     | poteto / Cursor team (adapted) | Race multiple models (`deepseek-v4.1-flash`, `claude-opus-5-5`, `gemini-4-neon`), pick the best base, and graft stronger ideas. |
| [`swarm`](skills/swarm/SKILL.md)                         | Manual     | poteto / Cursor team (adapted) | Split a large sweep, migration, or audit into N parallel worker slices (or a race) and merge into one report.                   |

## 3. Write & clean code

Use while writing or simplifying code.

| Skill                                            | Invocation | Origin / inspiration  | When to use                                                                                         |
| ------------------------------------------------ | ---------- | --------------------- | --------------------------------------------------------------------------------------------------- |
| [`code-comments`](skills/code-comments/SKILL.md) | Automatic  | Original              | Add concise ASD-STE100 function context, chunk labels, inline key/value notes, and JSX markers.     |
| [`simplify-code`](skills/simplify-code/SKILL.md) | Automatic  | Addy Osmani (adapted) | Cut unused code, duplicates, extra layers, and derivable DB fields without changing business logic. |

## 4. Review & verify (before shipping)

Use after writing code to catch bugs, breakage, UI issues, and race conditions.

| Skill                                                                                      | Invocation | Origin / inspiration           | When to use                                                                                             |
| ------------------------------------------------------------------------------------------ | ---------- | ------------------------------ | ------------------------------------------------------------------------------------------------------- |
| [`code-reviewer`](skills/code-reviewer/SKILL.md)                                           | Automatic  | Addy Osmani (adapted)          | Fast bug, type, naming, and scope review of a small local diff (confidence >= 80).                      |
| [`blast-radius`](skills/blast-radius/SKILL.md)                                             | Manual     | poteto / Cursor team (adapted) | Find breakage outside the diff that grep misses and prove safety by running real code.                  |
| [`interrogate`](skills/interrogate/SKILL.md)                                               | Manual     | poteto / Cursor team (adapted) | Multi-model adversarial review that asks which models to use and keeps only command-proven bugs.        |
| [`thermo-nuclear-code-quality-review`](skills/thermo-nuclear-code-quality-review/SKILL.md) | Manual     | Addy Osmani (inspired)         | Strict structural audit for giant files, spaghetti conditionals, and weak abstractions.                 |
| [`verify-ui`](skills/verify-ui/SKILL.md)                                                   | Manual     | Original / poteto (inspired)   | Drive UI flows in a real browser, check console/network effects, and build before/after PR screenshots. |
| [`verify-logic`](skills/verify-logic/SKILL.md)                                             | Manual     | Original / poteto (inspired)   | Model-check risky state machines, locks, retries, payments, and ledgers using TLA+ (`tlc`).             |

## 5. Writing & docs

Use for READMEs, RFCs, PR bodies, and commit messages.

| Skill                                                    | Invocation | Origin / inspiration               | When to use                                                                                                      |
| -------------------------------------------------------- | ---------- | ---------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| [`pr`](skills/pr/SKILL.md)                               | Automatic  | Matt Pocock & Dex Horthy (adapted) | Write people-first PR titles and bodies with small diagrams/pseudocode, before/after evidence, and merge danger. |
| [`technical-writing`](skills/technical-writing/SKILL.md) | Manual     | poteto / Cursor team               | Write or review docs, RFCs, PR descriptions, and commits using Diátaxis, Google style, STE, and Global English.  |
| [`unslop`](skills/unslop/SKILL.md)                       | Manual     | poteto / Cursor team               | Strip AI filler, buzzwords, and formatting tells from prose.                                                     |

## 6. Session & workflow upkeep

Use to recover context across threads or stop recurring agent mistakes.

| Skill                                                | Invocation | Origin / inspiration           | When to use                                                                                                               |
| ---------------------------------------------------- | ---------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------- |
| [`catch-up`](skills/catch-up/SKILL.md)               | Manual     | poteto / Cursor team (adapted) | Summarize what changed since your last message with small visuals and pending decisions.                                  |
| [`resume-from`](skills/resume-from/SKILL.md)         | Automatic  | Original                       | Continue work from a recent Claude Code, Codex, or Grok session (`/resume-from claude\|codex\|grok [id or description]`). |
| [`clean-artifacts`](skills/clean-artifacts/SKILL.md) | Manual     | Original                       | List files, caches, and processes the session left behind (except `/tmp`), then remove only what you confirm.             |
| [`guardrail`](skills/guardrail/SKILL.md)             | Manual     | poteto / Cursor team (adapted) | Turn repeated agent mistakes into architecture, types, lints, or tests instead of more prose.                             |
| [`reflect`](skills/reflect/SKILL.md)                 | Manual     | poteto / Cursor team           | Turn lessons from a finished task into concrete skill edits.                                                              |

## Code review skills compared

`code-reviewer`, `blast-radius`, `interrogate`, and `thermo-nuclear-code-quality-review` answer different review questions.

| Concern          | `code-reviewer`                                                     | `blast-radius`                                                               | `interrogate`                                                        | `thermo-nuclear-code-quality-review`                                           |
| ---------------- | ------------------------------------------------------------------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Primary question | Does this small diff have bugs, type/naming issues, or scope creep? | What could this break **outside** the diff that grep misses?                 | Can multiple adversarial models actually break this diff's intent?   | Does this make the codebase harder to maintain, and is there a simpler design? |
| Method           | Two passes (broad + adversarial) with concrete repro scenarios.     | Finds the 1 safety fact and proves it by running real code (`1`-`5` ladder). | User-chosen models try to break it; coordinator re-runs every repro. | Aggressive structural "code judo" audit of files, layers, and conditionals.    |
| Reporting bar    | Confidence >= 80 only.                                              | Proven vs. unproven safety fact + real command output.                       | Only findings proven by a failing command survive; guesses dropped.  | Presumptive blockers on structural regressions and >1k-line files.             |
| Invocation       | Automatic (model-invoked).                                          | Manual (`/blast-radius`).                                                    | Manual (`/interrogate`).                                             | Manual (`/thermo-nuclear-code-quality-review`).                                |

## Attribution

Many skills in this repo are adapted from or inspired by open-source skill collections from these authors:

| Author                                       | Source                                                                  | Adapted / inspired skills                                                                                                                                                                                                                                                             |
| -------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Lauren Tan (`@poteto`) & the Cursor team** | [`cursor/plugins`](https://github.com/cursor/plugins) (`pstack`)        | `architect`, `arena`, `blast-radius`, `catch-up`, `dig-deeper`, `expert-terms`, `guardrail`, `how`, `in-your-own-words`, `interrogate`, `reflect`, `swarm`, `teach`, `technical-writing`, `unslop`, `verify-logic`, `verify-ui`, `why`, plus reference copies in [`poteto/`](poteto/) |
| **Addy Osmani (`@addyosmani`)**              | [`addyosmani/agent-skills`](https://github.com/addyosmani/agent-skills) | `code-reviewer`, `simplify-code`, `thermo-nuclear-code-quality-review`                                                                                                                                                                                                                |
| **Matt Pocock (`@mattpocock`)**              | [`mattpocock/skills`](https://github.com/mattpocock/skills)             | `grill-me`, `pr`, and ASD-STE100 Simplified Technical English workflows (`code-comments`, `how`, `why`)                                                                                                                                                                               |
| **Dex Horthy / Humanlayer**                  | [`humanlayer/skills`](https://github.com/humanlayer/skills) (`show-me`) | Visual PR summary patterns (pseudocode, call/component/file trees, diff sketches) in `pr`                                                                                                                                                                                             |
