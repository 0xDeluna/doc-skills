---
name: pr
description: >-
  Write or update a pull request title and body with plain-English summary,
  minimal diagrams or pseudocode, before-and-after evidence (including
  screenshots via gh --attach), and one-way/two-way merge danger analysis. Use
  when creating or updating a PR.
---

# Pull request

Write a PR title and body for a reviewer who does not know the code or history. After reading the title and first two lines, the reviewer must know what changes and who it affects.

Check the repo's `CONTRIBUTING.md`, `AGENTS.md`, and `GLOSSARY.md` first. Repo rules override defaults below (for example, whether to include a model/harness footer).

## 1. Writing rules

Write for a reader with dyslexia and ADHD.

- Use ASD-STE100 Simplified Technical English: short sentences (max 20 words), active voice, one topic per sentence. No emoji. Skip preambles.
- Use the repo's domain words from `GLOSSARY.md` when one exists.
- Explain **what changes for people** (users, customers, staff, admins), not internal file, function, or table names. Avoid jargon (`backfill`, `snapshot`, `cron`, `webhook`, `enum`); if a technical term is required, explain it in plain words.
- Make each PR standalone. Do not rely on other PRs, old branches, or chat threads to explain it. For stacked PRs, write only `Merge this PR after #<number>.`.
- Leave out chores (formatting, config tidy-ups) and passing routine checks (lint, types, build).
- When updating an existing PR, mark completed checklist items `[x]` instead of deleting them.

## 2. Title

Use a conventional prefix (`feat:`, `fix:`, `refactor:`) followed by what changes for people in plain words. Max 72 characters.

| Avoid                                         | Prefer                                                  |
| --------------------------------------------- | ------------------------------------------------------- |
| `feat: snapshot dealer prices on order items` | `feat: pay Brands the dealer price for each Order item` |
| `fix: guard null shipment in sync cron`       | `fix: keep courier parcel status updates running`       |

## 3. Body template

```markdown
## Summary

<1-2 sentences: what changes and why>

<1-2 small visual views: plain-words flow, pseudocode, diff sketch, tree, or Mermaid>

- **<Role 1>:** <what changes for them>
- **<Role 2>:** <what changes for them>

<Optional: Database migrations, new env vars, or settings>

## Evidence

| Screen / Check | Before                         | After                          |
| -------------- | ------------------------------ | ------------------------------ |
| <name>         | <screenshot or failing output> | <screenshot or passing output> |

**Not tested:** <anything skipped or unverified>

## Merge Danger

**Door:** <two-way or one-way> — <1-line rollback note>

**Blast Radius:** <affected areas: money, mobile layout, migrations, consumers>

- [ ] <pre-merge or release step, if any>
```

## 4. Pick the smallest visual view

Use 1 or 2 views in `## Summary`, never all of them. Prefer a plain-words flow for user-facing changes; use code views only when the reviewer needs them.

| What the PR changes                   | Best view                                                                                                   |
| ------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| What people do and see                | Plain-words flow in a `text` block                                                                          |
| Logic or algorithm                    | Short pseudocode in a `text` block                                                                          |
| Runtime control flow                  | Indented call tree                                                                                          |
| UI layout or boundaries               | Component tree (only key state/modules)                                                                     |
| Wide refactor or file ownership       | Shallow file tree                                                                                           |
| Multi-step API, webhook, or data flow | Numbered Mermaid `sequenceDiagram` (`autonumber`, no `alt`/`opt`/`loop`, dark-mode `rgba(..., 0.14)` boxes) |
| Small change to an existing shape     | `diff` block of that flow, tree, or pseudocode                                                              |
| Mostly new code or target shape       | Short code block (max 10 lines)                                                                             |

## 5. Evidence and attachments

- **UI changes (best):** Attach desktop and mobile screenshots or recordings. Upload with `gh pr create --attach` (requires `gh` >= 2.106.0) and place `![Desktop view](./desktop.png)` inline in the body (`gh` replaces the path on upload):

```sh
gh pr create --attach './desktop.png#Desktop: checkout' \
  --attach './mobile.png#Mobile: checkout'
```

- **Non-UI changes:** Paste real execution proof — test output, query plan, TLA+ verdict, or short pseudocode of the test that failed before and passes now.
- Always state **Not tested** honestly.

## 6. Merge danger

- **Two-way door:** Cheap and safe to revert.
- **One-way door:** Hard or impossible to undo (destructive migration, deleted data, sent customer messages, external money movement).
- **Blast Radius:** Name concrete areas at risk (layout shift, mobile responsiveness, money/ledgers, stock, migrations, API consumers) and list every required pre-merge step as a `- [ ]` checklist.
