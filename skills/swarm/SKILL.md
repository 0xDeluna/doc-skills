---
name: swarm
description: >-
  Fan out N parallel workers across independent slices or a race, collect their
  verified results, and return one consolidated report. Ask the user which
  model(s) to use before launching workers. Use for /swarm, "swarm this",
  parallel sweeps, migrations, or multi-slice audits.
disable-model-invocation: true
---

# Swarm

Split a large job into parallel workers, collect verified outcomes, and return one clean report. Never paste raw worker dumps.

## 1. Frame

1. **Goal & done condition:** State what the swarm must return and what counts as done.
2. **Pick the shape:**
   - **Slices:** Partition the work into non-overlapping slices (files, modules, endpoints, tests).
   - **Race:** Give N workers the same brief and declare the winning rule upfront (`first pass`, `rank all`, or `best-of`).
   - **Mixed:** Partition into slices and race multiple workers on the riskiest slice.
3. **Ask the user which model(s) to use:** Never hardcode models. In T3 Code, check `orchestrator_capabilities`, then confirm the worker model(s) and worker count with the user unless already named.
4. **Isolate writes:** Read-only workers share the current checkout. Give writing workers separate scratch folders (`/tmp/swarm-<slug>/worker-<n>/`) by default. Ask the user before creating git worktrees (`isolation: "worktree"`).
5. **Pin exact inputs:** When verifying or measuring commits, name the exact SHAs and measurement method (sample count, unit, order) in every brief.

## 2. Fan out

Launch all N workers in parallel. Every worker brief must stand alone and include:

- Goal, exact slice (or race arm), and any pinned SHAs or method.
- Exact verification step to run.
- Output contract: return `PASS`, `ISSUES`, or `BLOCKED` with concrete evidence (`file:line`, command, or output). If a worker finds defects, list every provable issue, not just the first.

If a worker fails or drops out, continue with N-1 and record the dropout.

## 3. Aggregate

Read every finished worker result:

- Drop any result that omitted required SHAs or measurement method, and retry that slice once. After a second miss, record a **gap**.
- A gap or dropout never counts as `PASS`.
- For slice coverage, check that every required slice returned a result.
- For a race, apply the rule declared in Step 1 (`first pass`, `rank all`, or `best-of`).

## 4. Report

Write for a reader with dyslexia and ADHD. Plain Simplified Technical English (one idea per sentence, max 20 words). Skip filler and passing routine check chatter.

- **Verdict:** Total `PASS` / `ISSUES` / `BLOCKED` / gaps (or the race winner and rule used).
- **Results table:** Columns `Slice / Arm`, `Status`, `Evidence / summary`.
- **Issues found:** Compact grouped list with `file:line` or command proof (omit if none).
- **Risks & gaps:** Dropouts, retried misses, and any uncovered slices.
