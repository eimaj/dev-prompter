# Devkit — Shared Prompt-Gen Base

Read by `/dev`, `/dev-tab`, and `/dev-sa` before any execution step: persona lookup, the 4-part prompt contract, the cycle, the ask-on-real-gaps rule, and logging. Execution mechanics live in each SKILL.md.

- Dispatching surfaces (`/dev-sa`, `/dev-tab`) also read [`dispatch.md`](dispatch.md): the Git-safety, Style, and Logging blocks every delegated prompt carries.
- Read [`examples.md`](examples.md) only when unsure of a prompt's shape.

---

## 1. Look Up the Persona

Before writing any prompt, run `~/.claude/skills/_devkit/persona find <2-4 task keywords>`. It prints up to 5 `Name<TAB>statement[<TAB>notes]` lines from the task personas in `~/.claude/agents/personas.jsonl`; do not read that file directly.

- If a row matches the ask, copy its statement verbatim — do not paraphrase. If it has notes, follow them when assembling the prompt; never paste them into the persona line.
- If none fits (exit 1, or no row matches), derive one: `You are a <role>. Your only job is <task>.` Record it with `~/.claude/skills/_devkit/persona add "<Name>" "<statement>" "<deliverable>"`, which appends one line. Leave committing to the user.

---

## 2. The 4-Part Prompt Contract

Every prompt — run inline (`/dev`), dispatched to a subagent (`/dev-sa`), or opened in a new pane (`/dev-tab`) — is built from the same four parts, in order. A prompt missing any part is not ready to run.

A dispatched prompt wraps the parts in fixed blocks from `dispatch.md`, in this order: [Git safety] → Persona → Request → Deliverable → [Logging] → [Style]. The Model part is not prompt text; it is the Agent `model` param or the `herdr-tab --model` flag.

### Part 1 — Model
The tier the work runs at: `haiku` | `sonnet` | `opus`, passed as the Agent tool `model` param. Recommend a tier with a one-line why — never assume it silently.

| Tier | Use for |
|---|---|
| `haiku` | cheap, mechanical, high-volume, low-ambiguity (bulk edits, simple extraction, file moves, format conversions) |
| `sonnet` | the default — balanced reasoning for most research, review, and writing tasks |
| `opus` | hard reasoning, ambiguous/open-ended, high-stakes, or synthesis across many sources |

> For inline `/dev` the Model part is **informational only** — there is no dispatch, so nothing is passed to an Agent. Name the tier the work implies, then run it here in the current session.

### Part 2 — Persona
Who the agent is and what its singular job is. Copy the statement **verbatim** from `persona find` (§1) — do not paraphrase.

```
<persona statement from persona find>
```

### Part 3 — Request / Ask
The specific, scoped task plus ALL context the agent needs (a subagent or new pane has no memory of this conversation):
- Working directory / repo path
- Relevant file paths or glob patterns
- Background: 1–2 sentences

```
## Context
- Working directory: <path>
- Relevant files:
  - <path> — <what it is>
- Background: <1–2 sentences>

## Task
<specific, scoped, unambiguous description>
```

### Part 4 — Deliverable
The exact return format. Wording differs by surface:

| Surface | Deliverable closing |
|---|---|
| `/dev` (inline) | _(no special closing — output appears in this session)_ |
| `/dev-sa` (subagent) | `Return only this. No intermediate output, no raw file contents unless explicitly requested.` |
| `/dev-tab` (new pane) | _(no "Return only this" — this is an interactive session)_ |

---

## 3. The Cycle

`/dev`, `/dev-tab`, and `/dev-sa` all run **write → review → learn**. The **write** step is the surface-specific work (inline / in-subagent / in-pane); the other steps are shared.

- **write** — do the work on the chosen surface (inline, in the subagent, or in the new pane).
- **review** — run the `/pr-review` skill once on the finished change (not after every iteration) unless it is skippable: an advisory, multi-lens review that never posts and never blocks. Run it inline for `/dev`, after the subagent returns for `/dev-sa`, in or after the pane for `/dev-tab`.
  - **Decide from the diff, not a summary.** Read `git diff --stat` and the diff itself before deciding; a subagent's or pane's own description of its change is not enough.
  - **Skippable** means every changed file is one no agent loads (a README, a changelog, a human-only doc) or the change is mechanical (typo, formatting, rename) with no behavior change. Skill, prompt, `CLAUDE.md`, `AGENTS.md`, hook, and config files are never skippable: they change agent behavior even though they are markdown.
  - **Always review** a behavior change, agent-facing files, auth, input handling, external calls, or deletions.
  - When you skip, re-read the diff yourself and say in one line that the review was skipped and why.
- **learn** — `clog` a LEARNING (agent meta-feedback: a prompt gap, a corrected assumption, a reusable delegation tactic) or LESSON (a reusable concept) capturing what was surprising or worth keeping. **All three skills do this.**

---

## 4. Ask, Don't Assume (all skills)

If scope, deliverable, or a material unknown leaves a **real gap** that would change the prompt, ask — use the `AskUserQuestion` tool — before proceeding. Never assume your way past a genuine gap. Typical gaps:
- **Scope boundaries** — which dirs / files / repos are in or out.
- **Deliverable format** — a list? a file? a diff? a table? a yes/no + evidence?
- **Depth** — quick scan vs thorough sweep (this also drives the model tier).

Otherwise, **proceed.** There is no blanket "show the assembled prompt and wait for explicit approval" gate, and no mandatory model-confirmation round — draft the 4-part prompt and go. Ask only when there is something real to resolve; if the user already answered a gap in their request, don't re-ask it.

---

## 5. Logging

These skills rely on the clog hooks from `~/Code/clog` (installed into `~/.claude/settings.json` by its `setup.sh`). They are user-level, so they also fire in subagents and `/dev-tab` panes:

- `post-write-clog.sh` logs a `CODE` entry for each Write, Edit, MultiEdit, or NotebookEdit call.
- `pre-agent-clog.sh` logs an `ACTION` entry for each Agent dispatch that has a `description`.
- `post-action-log.sh` logs commits, pushes, and PRs.

Don't repeat those by hand. Log what no hook sees:

- A file changed through Bash (`sed`, `cat >>`, codegen, a formatter, `git apply`): `clog CODE "<what changed in <file>>"`
- Any other state change outside the hooks (a `gh` or other CLI mutation, an MCP write, a herdr pane, a `trash`): `clog ACTION "<what changed>"`
- Failure or timeout — never leave it silent: `clog FOLLOWUP "<skill>: '<task>' FAILED — <symptom>; retry with <narrower scope>"`
- The learn step (all skills), when the run surfaced something reusable:

```bash
clog LEARNING "<what was surprising / a prompt gap / a delegation tactic>" --family dev --kpi <effective|prompt_gap|failure>
```
