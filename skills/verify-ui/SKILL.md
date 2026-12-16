---
name: verify-ui
description: >-
  Verify UI changes end-to-end in a real browser, check console and network side
  effects, and capture before-and-after screenshots for the PR body. Use when a
  change touches UI, screens, layouts, forms, or user-facing web flows.
disable-model-invocation: true
---

# Verify UI

Drive the real app in a browser like a user and prove the UI change works. Produce clear before-and-after screenshots ready for the PR body.

Do not spawn subagents unless the user asks.

## 1. Read repo setup first

Inspect `package.json`, `AGENTS.md` / `CLAUDE.md`, and any repo-local `verify-*` skill to find:

- Startup command and local URL/port.
- Test login, sandbox credentials, or seed steps.
- Preferred browser tool (in T3 Code use `preview_*` when browser work was requested; otherwise use Playwright or `agent-browser`).

## 2. Capture Before (baseline)

Capture screenshots of the unchanged screen before testing your edits:

1. **Preferred:** Open the staging or production URL and screenshot the target viewports.
2. **Local baseline:** If no staging URL exists, ask the user before creating a temporary git worktree or switching branches.
3. If no baseline exists (brand-new screen), mark `Before` as _"New screen"_ in the table.

Save screenshots in a scratch folder outside the repo (for example `/tmp/verify-ui-<slug>/`) with clear names: `<screen>-before.png` and `<screen>-after.png`.

## 3. Launch and drive After

1. **Launch:** Start the local app with the repo's script (for example `bun run dev`), record its PID, and confirm the target route renders without build errors.
2. **Drive real paths:** Click through the real user journey using stable locators (ARIA roles, labels, text, `data-testid`), not blind coordinates.
3. **Check viewports:** Capture desktop, plus mobile width (`390x844`) whenever the change affects layout or responsive UI.
4. **Verify side effects:** Confirm zero console/page errors, clean network status codes, and the actual persisted/API result (not just visual pixels).
5. **Cleanup:** Stop only the dev server PID you started. Never kill unrelated processes and never delete the screenshot files.

## 4. Report and PR snippet

Write for a reader with dyslexia and ADHD. Use plain Simplified Technical English (max 20 words per sentence). Skip filler and passing linter/build chatter.

- **Verdict:** 1-2 short sentences stating whether the flow passed or failed.
- **Screenshots:** Embed screenshots inline in chat, and include a ready-to-paste PR block:

```markdown
### Before & after

| Screen          | Before                 | After                 |
| --------------- | ---------------------- | --------------------- |
| `<screen name>` | ![before](url-or-path) | ![after](url-or-path) |
```

- **Side effects checked:** Compact list of real API/DB/state checks confirmed.
- **Risks & gaps:** Untested viewports, auth states, error paths, or whether local `.png` files still need upload to GitHub PR assets.
