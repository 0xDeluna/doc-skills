---
name: arena
description: >-
  Run parallel candidates across different models on one non-trivial task, score
  them against a rubric, pick the strongest base, and graft the best parts of
  losing attempts into it. Use for /arena or "arena this".
disable-model-invocation: true
---

# Arena

Run multiple models independently on the same brief, pick the strongest base, and graft the best ideas from the other candidates.

Because this skill spawns cross-provider subagents, confirm with the user first if they did not explicitly ask for `/arena` or parallel models.

## 1. Frame

Every candidate receives the exact same brief, so the brief is the contract.

1. **Target artifact:** Name exactly what each candidate produces (design doc, patch, module, algorithm, or review).
2. **Rubric:** Define 3-6 concrete, gradeable criteria for this task. Candidates see only the task; you and the judge use the rubric.
3. **Model panel:** Call `orchestrator_capabilities` once if using T3 Code `delegate_task`, and pick at least 2-3 diverse seats from your configured providers:
   - **OpenCode Go:** `opencode-go/deepseek-v4.1-flash` (`providerInstanceId: "opencode"`, `options: { variant: "high" }`) — optional second OpenCode Go seat: `opencode-go/glm-5.3`
   - **Claude:** `claude-opus-5-5` (`providerInstanceId: "claudeAgent_opu"` or `"claudeAgent"`)
   - **Antigravity:** `gemini-4-neon` (`providerInstanceId: "antigravity"`, `options: { thought_level: "high" }`)
     If a provider or model is unavailable, say so and drop or swap only with user approval.
4. **Isolated outputs:** Give each candidate its own scratch output directory (`/tmp/arena-<slug>/candidate-<n>/`). For code patches that need isolated checkouts, ask the user before using `isolation: "worktree"`.

## 2. Fan out

Launch all N candidates in parallel with:

- The exact task and shared grounding file paths.
- Their isolated output path.
- Instruction to return the artifact plus a short rationale (what alternatives they considered and rejected).

If a candidate fails or drops out, continue with N-1 and note the dropout.

## 3. Cross-judge

After all candidates finish, run one read-only judge from a **different vendor** than your own model (for example: if you are Claude, judge on `gemini-4-neon` or `opencode-go/deepseek-v4.1-flash`; if you are Gemini, judge on `claude-opus-5-5`).

Have the judge score each candidate anonymously by path label against every rubric criterion and recommend a base.

## 4. Pick a base

Read every candidate end-to-end. Score criterion by criterion and compare against the cross-judge.

- Agreement confirms the pick.
- Disagreement means bias or an unclear rubric; re-read both rationales before deciding.
- Prefer the base a future maintainer can extend most easily. On ties, pick the smaller API and fewer moving parts.

## 5. Graft

Scan each losing candidate for 1-2 concrete improvements worth porting into the base. Fold each graft in cleanly under one coherent mental model instead of pasting mechanically.

- Strong convergence across candidates means high confidence; ship the consensus shape with no graft.
- Wild divergence means the brief was underspecified; re-frame and re-run instead of averaging.

## 6. Verify and report

Verify the final synthesized artifact directly by running real code/tests (never assume a merged result works).

Write for a reader with dyslexia and ADHD. Plain Simplified Technical English (max 20 words per sentence). Skip passing lint/build chatter.

- **Verdict:** Winning base model and 1-sentence reason, plus cross-judge agreement/disagreement.
- **Scorecard table:** Rubric criteria vs. each candidate (plus any dropouts).
- **Grafts table:** Columns `Graft taken`, `From candidate`, `Why kept`.
- **Rejected ideas:** Short list of major ideas left out and why.
- **Risks & gaps:** Unverified paths, dropped seats, or remaining tradeoffs.
