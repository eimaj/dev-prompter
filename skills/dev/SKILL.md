---
name: dev
description: Run a dev task directly in the current session. Use when the task is small, fast, and needs real-time iteration. No subagent dispatch, no new tab. Cycle — write inline, then review the finished change via /pr-review unless it is skippable, then learn (clog). Asks only on real gaps.
---

# Dev — Inline Execution (`/dev`)

## Trigger

**Use when:** the task is small, fast, or needs real-time iteration with the user. Output should appear in the main context. No dispatch overhead needed.

**Do NOT use when:**
- The task would read many files, run grep scans, or produce verbose intermediate output that bloats the parent session → use `/dev-sa` instead.
- The user wants to drive an interactive session step-by-step from a new pane → use `/dev-tab` instead.

---

## Step 1: Read SHARED.md

Before doing anything else, read `~/.claude/skills/_devkit/SHARED.md`: persona lookup, the 4-part prompt contract, the cycle, the ask-on-real-gaps rule, and logging. Skip `dispatch.md` — an inline run has no delegated context. Read `~/.claude/skills/_devkit/examples.md` only if unsure of the prompt's shape.

---

## Step 2: write — Run the Task Inline

Draft the 4-part prompt (per SHARED.md §2 — for inline the Model part is informational, no dispatch), ask only if there's a real gap (§4), then implement the work directly in the current session:

- No `Agent()` dispatch.
- No new herdr pane.
- Claude applies edits, runs commands, and produces output here in the main context.

---

## Step 3: review — `/pr-review` the change

Run the `/pr-review` skill once on the finished working diff, unless the diff is skippable under SHARED.md §3; when you skip, re-read the diff yourself and say why in one line. `/pr-review` is advisory and multi-lens; it never posts and never blocks. Surface its findings; don't act on them silently. `/pr-review` needs a git diff target: when the changed files are not inside a git work tree (`git rev-parse --is-inside-work-tree` fails in the changed files' directory), skip it and say so in one line. When the tree is a git work tree but holds unrelated dirty or untracked files, pass `/pr-review` the list of files you changed as its target. When there is no git target and the files are agent-facing or behavioral (new scripts, skills, prompts), dispatch an independent static-review subagent given the file paths, not your conclusions; re-read the files yourself only when they are not.

---

## Step 4: learn — clog a LEARNING / LESSON

Close the cycle: if anything was surprising or reusable, `clog LEARNING`/`LESSON` per SHARED.md §5.

---

## Signal Keywords
dev, inline, current session, run here, implement, quick task, small task, real-time, iterate, interactive, fast, review, pr-review, learn
