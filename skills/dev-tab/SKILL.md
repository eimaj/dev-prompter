---
name: dev-tab
description: Open a new interactive Claude Code session in a separate herdr pane. Use when the user wants supervised, step-by-step, or long-running work in a dedicated pane. Requires running inside herdr (HERDR_ENV=1). Cycle — write in the pane, then review the finished change via /pr-review unless it is skippable, then learn (clog). Asks only on real gaps.
---

# Dev Tab (`/dev-tab`)
<!-- Thin skill — prompt-gen steps live in ~/.claude/skills/_devkit/SHARED.md -->

## Trigger

**Use when:** the user wants to open a new interactive Claude Code session in a separate herdr pane and pre-load it with a task or review prompt. The new session is fully interactive — the user drives it from the new pane.

**Requires herdr:** this skill only works when running inside a herdr-managed pane (`HERDR_ENV=1`). Outside herdr, the script hard-fails — use `/dev` or `/dev-sa` instead.

**Do NOT use when:**
- You need a one-shot result returned to this session → use `/dev-sa` instead.
- The task is small and fast → use `/dev` instead.
- The task has no natural back-and-forth (pure background work) → use the `Agent` tool directly.

---

## Step 1: Read SHARED.md and dispatch.md

Before doing anything else, read `~/.claude/skills/_devkit/SHARED.md` (persona lookup, the 4-part prompt contract, the cycle, the ask-on-real-gaps rule, logging) and `~/.claude/skills/_devkit/dispatch.md` (the Git-safety, Style, and Logging blocks every pane prompt carries). Read `~/.claude/skills/_devkit/examples.md` only if unsure of the prompt's shape.

---

## Step 2: write — Open a herdr Pane

Draft the 4-part prompt (per SHARED.md §2) wrapped in the dispatch.md blocks, ask only if there's a real gap (§4), then:

1. **Write the prompt to a file:**

   ```
   ~/Code/logs/reports/dev-tab/YYYY-MM-DD-<slug>.local.md
   ```

   If the task is tied to a project, use `~/Code/logs/<project>/briefs/YYYY-MM-DD-<slug>.local.md` instead.

   Tab prompts differ from subagent prompts — **do not include** "Return only this. No intermediate output." language. This is an interactive session.

2. **Invoke the script:**

   ```bash
   ~/.claude/skills/dev-tab/herdr-tab /path/to/prompt.md
   ```

   The script splits a new herdr pane (right of current, focused) and runs `claude --verbose < <prompt-file>` (invoked directly — no reliance on the `cc` alias). It targets `--pane`, else `HERDR_PANE_ID`, falling back to the focused pane when that id is stale, and hard-fails if `HERDR_ENV` is not `1`.

   By default the pane stops at permission prompts for the user to approve. Pass `--bypass` to add `--dangerously-skip-permissions`; auto mode may deny it.
   Use `--model <name>` (e.g. `--model fable`) to pin the new session's model.
   When this session is linked to a `/pm-start` project, the script prepends a "run `/pm-link` first" step so the new pane joins the same project; `--pm <root|slug>` names a project explicitly and `--no-pm` turns it off.

   Open one pane per independent change; batch changes into one pane only when they depend on each other or the user asks.

3. **Log the pane reference:**

   ```bash
   clog ACTION "dev-tab: opened cc on <pane> — <one-line task summary>" --session "$CLAUDE_CODE_SESSION_ID"
   ```

---

## Step 3: review — `/pr-review` the change

Once the pane's change is finished, read its diff and run the `/pr-review` skill on it once — an advisory, multi-lens review (never posts, never blocks) — and surface its findings, unless the diff is skippable under SHARED.md §3; when you skip, re-read the diff yourself and say why in one line.

---

## Step 4: learn — clog a LEARNING / LESSON

Close the cycle: if anything was surprising or reusable, `clog LEARNING`/`LESSON` per SHARED.md §5.

---

## Signal Keywords
dev-tab, new tab, herdr tab, herdr pane, interactive session, open cc, open claude, new pane, walkthrough, step by step, supervised session, permissionMode, bypassPermissions, autoMode, bare mode, agent view, review, pr-review, learn
