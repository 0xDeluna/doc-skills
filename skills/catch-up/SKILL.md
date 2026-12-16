---
name: catch-up
description: >-
  Catch the user up on what changed in this chat since their last message, in
  plain English and small visuals. List every decision waiting on them so they
  can decide from the reply alone. Use for /catch-up.
disable-model-invocation: true
---

# Catch up

Catch the user up on everything since the last message they wrote. Notifications and subagent results are not user messages. Assume the user remembers their last message and nothing after it.

Keep this turn read-only. Do not edit code, start jobs, or post anything. Do not spawn subagents.

## 1. Gather what changed

Collect your own work, subagent results, and PR/CI/branch state since the user's last message.

Separate **finished work** from **action items**. An action item is a call only the user can make (product choice, approval, irreversible action, or missing access). Include older unresolved action items too. Never invent a call to fill space.

For each action item, collect:

- Link or PR/branch name the user knows.
- What changes for users.
- Evidence behind your pick (write `unknown` if missing).
- Risk (even when low).
- Your recommended pick.

## 2. Structure the reply

Write for a reader with dyslexia and ADHD. Use plain Simplified Technical English (one idea per sentence, max 20 words). Skip hashes, file paths, commands, and passing lint/type/build chatter unless needed to decide.

1. **Opening line:** One short sentence naming what waits on the user, or saying nothing does. If nothing happened and nothing waits, say so and stop.
2. **Visuals first (when helpful):** Embed screenshots/videos inline. Draw a small Mermaid diagram (max 6 boxes, plain labels, dark-mode `rgba(..., 0.14)` tints, no `alt`/`opt`/`loop`) only when a picture explains a flow, dependency chain, or before/after faster than text. Never repeat the same fact in both diagram and text.
3. **What happened (under 100 words):** Compact table or short bullets grouped by what the user asked for. State the outcome plainly (_"Search was slow from a missing index"_, not _"Search review: done"_). Mark visible UI changes _"No screenshot yet"_ if none were captured. Note any remaining work you can do yourself in one line.
4. **Decisions waiting on you:**
   - **Single item:** One compact bullet or row with the call, your pick, user impact, evidence, and risk.
   - **Multiple items sharing a call:** State the call and default pick once, then a compact table ordered riskiest first.
   - **Options to pick between:** Compact table showing each option's gain, cost/risk, and current state.
5. **Risks & gaps:** Anything unverified, blocked, or deferred.
