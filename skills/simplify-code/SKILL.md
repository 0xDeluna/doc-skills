---
name: simplify-code
description: Simplify code aggressively without a change to business logic. Use when the user asks to clean up, shrink, or simplify named code, the changes of this task, a PR, or a PR stack, or asks for a technical review of a PR that only simplifies.
---

# Simplify

Remove as much code, structure, and stored data as you can. The result must do the same business work with fewer parts.

Each part must have a reason to exist now. A part that has no current reason goes. "We can need it later" is not a reason.

## The two limits

These two limits are absolute. All other rules in this skill are less important than these two.

1. **Stay in the scope.** Change only the code in the scope. Step 1 finds the scope.
2. **Keep the business logic the same.** These items must not change:
   - the values that users and callers see;
   - the data that the system writes, and what that data means;
   - the calls to other systems, and the order of the effects;
   - which errors occur, and when.

A fix can need a change outside the scope, such as a move of a module or a change to how modules depend on each other. Do not apply it. Write it in the list for the user. You give this list to the user at the end.

## The two questions

Ask these two questions about each part in the scope:

- **"What breaks if I remove this?"** If the answer is "nothing that the business needs", simplify the part or remove it.
- **"Must these parts change together?"** Two parts that must change together belong in one place. Two parts that change for different reasons stay separate, even when they look the same. If you are not sure, use the git history: look at which files changed together in past commits.

## Procedure

### 1. Find the scope

Use the scope that the user gives. If the user gives no scope, use the files that changed in the current task. For a PR, the scope is the diff of the PR. For a PR stack, the scope is the diff of all PRs in the stack.

Read the code in the scope, its callers, its tests, and the repository rules (`AGENTS.md`, `CLAUDE.md`, and the rule folders that they name).

This step is complete when you can say:

- which files, interfaces, tables, and migrations are in the scope;
- what business work the code does;
- which tests or checks examine that work.

If you do not know what business work some code does, do not change it. Write it in the list for the user.

### 2. Find all problems

Do not change the code yet. Examine every part in the scope with the two questions. Write each problem in a list, with the file and the line.

- **Code with no user.** Remove functions, procedures, props, options, flags, exports, branches, and values that nothing uses. Remove redirects for URLs that were never live. First, look for callers that a text search can miss: dynamic calls, routes, jobs, and public APIs.
- **Options that always have the same value.** Replace a parameter, a generic type, or a flag that every caller sets the same with that value. Replace a factory, a strategy, or a registry that has one case with that case. Remove a feature flag that is always on or always off, and its dead branch.
- **Layers that add nothing.** Put a helper or a small file that has one user into that user. Remove wrappers, layers that only pass data on, mappers that copy fields one to one, and files that only export again. Remove an interface that has one implementation and no test that uses a second one.
- **Copies.** Keep one copy of logic or values that must change together. Use a shared helper that the repository already has before you write a new one. Keep code separate when it only looks the same.
- **Code that a built-in can replace.** A loop that a standard function can replace, for example `map`, `filter`, or `groupBy`. A filter, a join, or a sum in application code that one SQL query can do.
- **Stored values that the code can calculate.** Calculate totals, counts, copied state, and copies of data from a different source when the code needs them. Keep a stored value when it records the value at one time, and the source can change later. Keep it when a current query filters or sorts on it.
- **Implicit state.** State that the code does not show in one named place:
  - a module-level or global variable that one part writes and a different part reads;
  - a group of true/false fields or `null` checks that together mean one state, such as `isLoading && !error && data`;
  - a call order that callers must know, such as `init()` before `run()`.

  Make the state explicit: pass the value as a parameter, use one named state field with fixed values, or make the order part of the interface. If this change can change business logic or stored data, do not change it. Ask the user if they want to change to explicit state.

- **Special cases.** Code that exists for one situation and does not come from how the system works:
  - an `if` for one value;
  - a parameter for one caller;
  - an error that the code catches and ignores;
  - a retry or a `sleep`;
  - a test that is turned off.

  Keep a special case when the system still needs it.

- **Code that does nothing.** A `try`/`catch` that only throws the same error again. An `async` function that has no `await` and does not need to return a promise.
- **Checks that cannot fail.** Remove guards against values that a type, a database constraint, or an earlier check makes impossible. Keep a guard on data from outside the system, or where the runtime does not enforce the type, for example after a cast or JSON parse. Keep a guard when its removal changes which error occurs.
- **Work-arounds for tools.** Code that keeps a banned pattern in a new shape so that the lint rule does not see it. Examples:
  - `...(cond && { a })` in place of `cond ? { a } : {}`;
  - a `flatMap` that changes an outside list and returns `[]`;
  - an `in` check that exists only for the type checker.

  A passing lint check does not show that the code is clean. Fix the cause.

- **Comments that do not help.**
  - Remove a comment that repeats the function name, the next line, or obvious syntax. Example: `// get user` above `getUser(id)`.
  - Remove a comment that is not true now, and a reference to a plan, such as "decision 5.2", "Phase 3", or "step 12". Write the rule itself in one sentence, or remove the comment.
  - Remove the comment of a work-around when you remove the work-around. Example: `// wait 100ms because the cache is not ready`.
  - Remove banner separators such as `// ---` or boxed headers.
  - Keep concise signposts and external context: 1-line function context comments (or JSDoc) for non-obvious functions, short chunk labels in large functions, 1-line file section labels, JSX/HTML `{/* heading */}` region markers, end-of-line key/value notes (`// 5 min TTL`), and facts outside the code (`// the proxy drops websockets, so we poll`).
- **Tests that do not find bugs.** A test must fail when the business work breaks, and only then. Remove tests that cannot fail, tests that only repeat the calculation of the code, and tests of removed helpers that a different test covers. Change a test that depends on internal code so that it tests the behavior. Merge copied test setup.
- **Broken repository rules.** Compare each changed file with the repository rules. If the design must break a rule, tell the user. Ask to change the rule in the same PR.

If the scope adds or changes database tables, columns, or migrations, read [references/database.md](references/database.md) and apply it.

If the scope is a stack of PRs, also find work that one PR adds and a later PR removes or replaces. Remove that work from the earlier PR.

This step is complete when you examined every part in the scope with the two questions.

### 3. Find the fixes

For each problem, find the fix. Look for one fix that solves several problems. Write each fix above the problems that it solves, as the "Decision log" section below shows. Do not fix the special cases one at a time.

When two fixes give the same result, use the fix with fewer parts. If they have the same parts, use the fix with fewer lines.

If you find a bug, do not fix it as part of the simplification. Write it in the list for the user.

If the user asks for review comments and not for changes, do not change the code. Write the comments as [references/review-comments.md](references/review-comments.md) tells you, and stop after that.

### 4. Make the changes

Apply each fix in the log. Remove first. Then join copies. Then make the code that stays straight:

- Replace nested ternary operators with `if` branches or a lookup table.
- Use short names that the code near it already uses. Use a maximum of three nouns in a name. Add the unit when the value is not clear without it, for example `timeoutMs`.
- Let the compiler find local types. Keep explicit types only where data comes into or goes out of a module.

Do not add a new package to simplify code. Change the tests last.

### 5. Do the checks

Run the tests, type checks, lint, and build checks for the scope. Do not make a test less strict to make it pass. If a test fails because the business logic changed, undo the change that caused it.

Examine the final diff against the two limits. Make sure that each part that stays has a reason to exist now.

This step is complete when all checks pass and the diff obeys the two limits.

### 6. Report

Give the user the decision log. Also tell the user:

- any check that failed or that you could not run;
- the list of items outside the scope, bugs, and business logic questions that you did not change.

## Decision log

Write each fix first. Under it, write the problems that it solves:

```md
- Calculate `total` from `items`, so that the stored total and its update code can go.
  - `src/add-item.ts:40` adds each item to `parent.total`.
  - `src/remove-item.ts:18` sets `parent.total` again, with a different rounding.
```
