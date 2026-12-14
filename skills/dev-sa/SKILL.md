---
name: dev-sa
description: Delegate the current ask to a one-shot subagent to protect the parent session from token-heavy work. Use when the task involves broad file reads, grep scans, log analysis, or multi-step research. One-shot — no Writer/Reviewer cycles. Cycle — write in the subagent, then review the finished change via /pr-review unless it is skippable, then learn (clog). Asks only on real gaps.
---

# Dev Subagent Delegation (`/dev-sa`)
<!-- Thin skill — prompt-gen steps live in ~/.claude/skills/_devkit/SHARED.md -->

## Trigger

**Use when:** the current ask is research-heavy, requires reading many files, grep scans, log analysis, or any multi-step investigation where intermediate output would bloat the parent session's context.

**Do NOT use when:**
- The task requires real-time iteration with the user, or when the parent session must act on each step before the next can proceed → use `/dev` instead.
- The user wants to drive an interactive step-by-step session in a new pane → use `/dev-tab` instead.
- The work needs an MCP server a subagent cannot reach (Snowflake and Mixpanel calls ran only in the main session; claude-artifacts works from a `general-purpose` subagent) or per-step user approvals, as `pa-eow` does: run it in this session and dispatch only its independent review or research parts as plain Agent calls.

---

## Step 1: Read SHARED.md and dispatch.md

Before doing anything else, read `~/.claude/skills/_devkit/SHARED.md` (persona lookup, the 4-part prompt contract, the cycle, the ask-on-real-gaps rule, logging) and `~/.claude/skills/_devkit/dispatch.md` (the Git-safety, Style, and Logging blocks every dispatched prompt carries). Read `~/.claude/skills/_devkit/examples.md` only if unsure of the prompt's shape.

---

## Step 2: write — Dispatch via Agent()

Draft the 4-part prompt (per SHARED.md §2 — the Model part is the Agent `model` value) wrapped in the dispatch.md blocks, ask only if there's a real gap (§4), then:

1. **Choose the subagent type:**

   | Ask type | Subagent type |
   |---|---|
   | Search, find, grep, "where is X defined?" | `Explore` |
   | Read and summarize logs or large files | `Explore` |
   | Write files, run commands, edit code | `general-purpose` |
   | Multi-step: research then write an artifact | `general-purpose` |

   `subagent_type` also accepts any custom agent name matching a file in `.claude/agents/*.md` or `~/.claude/agents/*.md` — pass the agent's `name` field directly (e.g. `"subagent_type": "statusline-setup"`).

   A `/pm-start` project link needs no step here: a subagent runs under this session's id, so conductor files its writes and `clog` tags under the same project. Never tell the subagent to run `/pm-link`.

2. **Dispatch.** `description` is required: `pre-agent-clog.sh` logs the dispatch from it and logs nothing when it is empty (SHARED.md §5).

   ```
   Agent({
     description: "<3-5 word summary>",
     subagent_type: "Explore",    // or "general-purpose"
     model: "sonnet",             // the Part 1 tier — haiku | sonnet | opus
     prompt: "<brief>",
     run_in_background: false     // wait for result before replying to user
   })
   ```

   Set `run_in_background: true` only when you have independent work to do in parallel.

   Brief-writing tactics:
   - To fix every occurrence of something, name the pattern ("every measurement count"), not a list of lines; a line list left three occurrences unfixed.
   - To scope a fix to a leak or a removal, have the subagent grep the variable across the whole call chain; a ticket that names one site can miss a second.
   - To remove or rename a hook, script, or file, have the subagent grep its side outputs (marker files, counters, env vars) across every repo and config directory that installs or reads it, not just its name; a consumer in another repo read a removed hook's marker.
   - When the target is prose or a claim about a skill, say that skill and prompt files count as evidence; a subagent that searched only code dropped a true claim as unverifiable.
   - Verify the shape of the target (for example a project's issue count) before writing a per-item brief.
   - Name any test that greps skill prose for literals as in scope when a rename changes that wording; otherwise updating it reads as test tampering.
   - Never tell the subagent to work around a hook (for example trash and rewrite a file to avoid the Write-on-existing guard); the auto-mode classifier denies it. Write the result to a new path instead.
   - To review a PR ref, fetch the PR ref alone or use the `gh` `headRefOid`; `git fetch origin main pull/N/head` leaves `FETCH_HEAD` on main.

3. **Present the result:** one or two sentences of framing, then the conclusion. Do not relay the subagent's full output verbatim if it is long — extract the relevant parts and summarize the rest.

4. **Log the outcome**, since no hook sees it. On failure or timeout, always `clog FOLLOWUP` (SHARED.md §5). On success, `clog ACTION "dev-sa: '<task>' — <what the subagent found>"` when the finding is worth keeping; skip it when the result is already in a file or commit. The subagent's Write/Edit changes are already logged by `post-write-clog.sh`.

> **Routing gate:** if the ask needs multiple phases (write → review → retro), will produce tracked artifacts, or involves iterative cycles, `/dev-sa` is the wrong tool: it is for one-shot delegation. Split the work into one-shot tasks, or run it in this session with `/dev`.

---

## Step 3: review — `/pr-review` the change

If the subagent changed files, read their diff, then run the `/pr-review` skill on it once — an advisory, multi-lens review (never posts, never blocks) — unless the diff is skippable under SHARED.md §3; when you skip, re-read the diff yourself and say why in one line. Never judge skippable from the subagent's summary. Run it in this session, not inside the delegated subagent: a subagent told to invoke /pr-review ran no lens sub-agents and skipped the repo rules. If a reviewer must be delegated, the brief has to say it must run the lens sub-agents and load the named rule files, and report if it could not.

Surface its findings. A pure read or research run that changed no files skips straight to learn.

**Typed `/dev-sa /pr-review <target>`:** the user asked for a review, so it always runs; the skippable check does not apply. Skip Step 2 (no wrapper subagent) and run `/pr-review` on the named target (a PR, a branch pair, or the working diff) in this session; `/pr-review` dispatches its own lenses. With no target named, use `/pr-review`'s own target resolution.

---

## Step 4: learn — clog a LEARNING / LESSON

Close the cycle: if the run surfaced a prompt gap, a wrong assumption, or a reusable delegation tactic, `clog LEARNING`/`LESSON` per SHARED.md §5.

---

## Signal Keywords
dev-sa, subagent, delegate, offload, context-protection, token-heavy, exploration, research, Explore, general-purpose, review, pr-review, learn
