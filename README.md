# dev-prompter

Skills that turn a dev request into a structured prompt and run it inline, in a subagent, or in a new herdr pane.

For Claude Code users who delegate dev work and want every delegation to follow the same prompt contract, review step, and logging discipline.

> [!IMPORTANT]
> It is a personal tool written with Claude Code, provided as is (see [LICENSE](LICENSE)), with no support and no promise of stability. Please read the code before you rely on it.

## What it does

Four skills: three dev skills that share one base, `skills/_devkit/SHARED.md`, so persona selection, the prompt contract, the review and learn cycle, and logging stay the same on every surface, plus `/pr-review`, the review step all three call.

Scripts first, AI second. The fixed steps are scripts: `skills/_devkit/persona` finds and records personas, and `skills/dev-tab/herdr-tab` opens the pane. The skills call those scripts instead of having the model read the persona catalog or build the pane command on every run, so those steps cost no tokens.

| Skill | Surface | Use when |
|---|---|---|
| `/dev` | Current session | The task is small and fast, and needs real-time iteration. |
| `/dev-sa` | One-shot subagent | The task is token-heavy (broad file reads, grep scans, log analysis, multi-step research) and would bloat this session. |
| `/dev-tab` | New herdr pane (interactive session) | The work is supervised, step-by-step, or long-running. |
| `/pr-review` | Calling session, one subagent per lens | You want a deep advisory review of a diff, branch pair, or PR. The three skills above also call it on finished work. |

Every skill runs the same cycle: write, review, learn.

- Review passes the finished change through `/pr-review`, an advisory multi-lens review (Saboteur, New Hire, Security Auditor, Test-coverage, Simplify) that never posts and never blocks. It is skipped only when no changed file is one an agent loads, or the change is mechanical; skill, prompt, and config edits are always reviewed (`skills/_devkit/SHARED.md` §3).
- File edits, Agent dispatches, and commits are logged by the hooks from [clog](https://github.com/eimaj/clog), which these skills expect to be installed.
- Learn logs a `clog` LEARNING or LESSON entry for anything surprising or reusable.

Claude Code picks a skill from its frontmatter description. The table is for you and is not loaded at run time.

## Install

Prerequisites:

| Dependency | Required | Notes |
|---|---|---|
| [clog](https://github.com/eimaj/clog) | No | Records the learn step. Without it, skip the `clog` calls. |
| `herdr` | `/dev-tab` only | Opens the new pane. Requires running inside herdr (`HERDR_ENV=1`). `/dev` and `/dev-sa` do not use it. |

The skills reference `~/.claude/...` paths, so install there:

```bash
cp -r skills/_devkit skills/dev skills/dev-tab skills/dev-sa skills/pr-review ~/.claude/skills/
cp agents/personas.jsonl agents/personas.md ~/.claude/agents/
```

If you already keep `~/.claude/agents/personas.jsonl`, append the lines you want instead of overwriting, then run `skills/_devkit/persona lint` to catch duplicate names.

To scope the skills to one repo, copy the same directories into `<project>/.claude/skills/` and the catalog into `<project>/.claude/agents/personas.jsonl` (or point `PERSONAS_FILE` at it). Update the `~/.claude/...` paths inside the skill files to the project-local copies.

## Quick start

```text
/dev-sa find every caller of parseConfig in this repo
```

`/dev-sa` dispatches a subagent (persona Codebase Explorer, model sonnet), returns the result, runs `/pr-review` on any change that is not skippable, then logs a LEARNING if anything is worth keeping.

```text
/dev-sa /pr-review 123
```

A typed `/dev-sa /pr-review <target>` skips the subagent and runs `/pr-review` on the target in the calling session. It always runs, even on a change the skippable rule would pass over.

## The prompt contract

Every prompt the skills produce has four parts, in order:

1. Model: haiku, sonnet, or opus, with a one-line reason.
2. Persona: a statement from `agents/personas.jsonl`, found with `persona find` and copied verbatim.
3. Request: the scoped ask plus all context the receiving surface needs, since it has no memory of your conversation.
4. Deliverable: the exact return format.

The one hard rule: ask, don't assume. If scope, deliverable format, or depth leaves a gap that would change the prompt, ask before proceeding. Otherwise draft the contract and run it. Details are in `skills/_devkit/SHARED.md`, `skills/_devkit/dispatch.md` (the blocks every delegated prompt carries), and `skills/_devkit/examples.md`.

## Dispatch blocks

Every prompt sent to a subagent or pane carries blocks from `skills/_devkit/dispatch.md`:

- Git safety goes first, above the persona, so the delegate treats "do not commit" as the frame rather than one constraint among many.
- Logging names `--kpi <effective|prompt_gap|failure>` on every LEARNING. Keep the block in `dispatch.md` and the learn-step example in `SHARED.md` consistent.

## Configuration

| Setting | Applies to | Effect |
|---|---|---|
| `PERSONAS_FILE` | `persona` | Catalog path. Default `~/.claude/agents/personas.jsonl`. |
| `--bypass` | `herdr-tab` | Adds `--dangerously-skip-permissions`. Off by default, so the pane prompts for permissions. |
| `--pm <root\|slug>` | `herdr-tab` | Links the new session to a conductor `/pm-start` project. By default it inherits the calling session's link. |
| `--no-pm` | `herdr-tab` | Skips the project link. |
| `--model <name>` | `herdr-tab` | Pins the new session's model, for example `--model opus`. |
| `--pane <id>` | `herdr-tab` | Splits from this pane instead of the current one, for example `w1:p1F`. |
| `--direction <dir>` | `herdr-tab` | Split direction: `right` (default), `down`, `left`, or `up`. |

## Related tools

- [clog](https://github.com/eimaj/clog): logs every meaningful action, decision, and learning from a coding session to a daily JSONL file.
- [conductor](https://github.com/eimaj/conductor): personal-assistant and project-manager skills for Claude Code that open, track, and close work across sessions.

## Contributing

Run the tests (CI also runs `shellcheck` on `skills/dev-tab/herdr-tab` and `skills/_devkit/persona_test.sh`):

```bash
bash skills/_devkit/persona_test.sh
```

```text
skills/_devkit/    SHARED.md, dispatch.md, examples.md, persona (find/add/lint), persona_test.sh
skills/dev/        inline surface
skills/dev-sa/     subagent surface
skills/dev-tab/    herdr pane surface, herdr-tab launcher
skills/pr-review/  review step the dev family calls
agents/            personas.jsonl (task and lens personas), personas.md (catalog format)
```

Credits: the `/pr-review` lenses are adapted from the MIT-licensed "adversarial-reviewer" skill by ekreloff (via github.com/alirezarezvani/claude-skills) and Anthropic's MIT-licensed `pr-test-analyzer` agent (`anthropics/claude-plugins-official`). The persona methodology, severity model, and anti-patterns are preserved. Repo-specific test conventions and the CI blocking and verdict contract are dropped, so the engine is advisory only. The Simplify lens is new here.

## License

MIT. See [LICENSE](LICENSE).
