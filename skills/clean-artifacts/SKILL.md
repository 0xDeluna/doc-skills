---
name: clean-artifacts
description: >-
  List every file, cache, and process this agent session left behind, explicit
  or implicit, then remove only what the user confirms. Keeps /tmp. Use for
  /clean-artifacts.
disable-model-invocation: true
---

# Clean artifacts

Find every **leftover** this session put on the machine, and remove only the ones the user approves.

A **leftover** is anything this session created that the user did not ask to keep. A **deliverable** is anything the user asked for: requested files, commits, installs, and config edits. Keep every deliverable.

Do not spawn subagents unless the user asks.

## 1. Fix the session window

Find the session start time. Use the earliest timestamp in this transcript. If you cannot find one, use the start time of your own agent process (`ps -o lstart= -p <pid>`).

Use this time as the cutoff for every filesystem and process check below. Anything older than the cutoff existed before the session. Keep it.

## 2. Build the inventory

Walk the transcript first. List every tool call and command that wrote to disk or started a process, on this machine and on every remote host you reached (for example over `ssh`). Then confirm each one with the checks below.

| Kind               | What to look for                                                                                                                                                                                   | How to find it                                                                                             |
| ------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Explicit files** | Files and folders you wrote or downloaded: scratch scripts, models, logs, `curl -o` targets.                                                                                                       | Transcript `Write`/`Edit`/redirect targets. `git status --porcelain --ignored` in each repo you touched.   |
| **Implicit files** | Output that a command wrote for you: TLC `states/` folders and `*_TTrace_*.tla` files, `dist/`, `build/`, `target/`, `.next/`, `__pycache__/`, coverage reports, lockfiles from a one-off install. | `find <dir> -newermt '<cutoff>' -not -path '*/.git/*'` on the working dirs and every dir a command ran in. |
| **Cache growth**   | New entries in tool caches: `~/.gradle`, `~/.m2`, `~/.cache/<tool>`, `~/.bun/install/cache`, Docker images and volumes.                                                                            | `find <cache> -maxdepth 2 -newermt '<cutoff>'`, `docker ps -a`, `docker images`, `docker volume ls`.       |
| **Processes**      | Anything still running that you started: Gradle or Kotlin daemons, dev servers, file watchers, `java` from `tlc`, Docker containers, `ssh` tunnels, background shells.                             | `ps -eo pid,ppid,lstart,args`, filtered to start times after the cutoff. `ss -ltnp` for listening ports.   |

**Keep these out of the leftover list:**

- **`/tmp`:** It is `tmpfs` and clears on reboot. List paths under `/tmp` once, in a single **Kept in /tmp** line, so the user knows they exist. Processes started from `/tmp` still count as leftovers.
- **Deliverables:** Keep everything the user asked for.
- **Pre-existing data:** Keep anything older than the cutoff. Inside a shared cache, list only the new entries. The whole cache folder is never a leftover.
- **Tracked repo changes:** Keep edits to git-tracked files. Those are code changes, not artifacts.

Inventory is done when every command in the transcript that wrote to disk or started a process maps to a row, or to a reason it left nothing.

## 3. Ask before removing

Show the inventory as one table, ordered by size, largest first. Columns: `#`, `Leftover`, `Kind`, `Size or PID`, `Created by` (the command that made it).

Then ask which rows to remove. Use the structured question tool when one exists (`AskUserQuestion`, `ask_question`). Offer **Remove all (Recommended)**, **Pick rows**, and **Keep all**. Wait for the answer. Remove nothing before the user confirms.

## 4. Remove the confirmed rows

Act only on the rows the user approved, one row at a time:

- **Files and folders:** Resolve the real path first. Move it with `trash-put` (or `gio trash`) when one exists, so the user can restore it. Use `rm -rf` only when no trash tool exists, and say so in the reply.
- **Processes:** Stop them gracefully first: `gradle --stop`, `docker stop`, or `kill -TERM <pid>`. Wait 5 seconds, then check again. Use `kill -KILL` only on a process that is still alive.
- **Docker objects:** Remove the exact container, image, or volume IDs from the table. Use exact IDs, never `prune`.
- **Remote hosts:** Run the same steps over `ssh` on the host that holds the row.

Check each row after removal (`test -e`, `ps -p`). A row is done when the check shows it gone.

## 5. Structure the reply

Write for a reader with dyslexia and ADHD. Use plain Simplified Technical English (one idea per sentence, max 20 words).

1. **Verdict:** One line. For example, _"Removed 6 of 7 leftovers, 1.2 GB freed."_
2. **Result table:** Columns `Leftover`, `Action` (`Trashed`, `Deleted`, `Stopped`, `Kept`, `Failed`), `Note`.
3. **Kept in /tmp:** One line with the paths.
4. **Risks & gaps:** Name anything you could not attribute to this session with certainty. Name any `rm -rf` you used instead of trash. Name any host you could not reach.
