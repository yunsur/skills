Quickstart:

```bash
npx skills add yunsur/skills --skill=commit
```

```bash
npx skills update commit
```

[Source](https://github.com/yunsur/skills/tree/main/skills/engineering/commit)

## What it does

`commit` runs tests against the staged changes, generates a conventional commit message from the diff, and commits — all in one invocation. The defining constraint: this is a **quality gate**; if tests fail, the commit does not happen. The user signals deliberation by typing `/commit`, and that signal is the only thing that triggers it — the skill never fires itself.

You can provide a commit message inline: `/commit feat(auth): add login endpoint`. When omitted, the skill analyses the staged diff and generates one automatically, then asks for confirmation before committing.

## When to reach for it

You invoke this by typing `/commit` — the agent won't reach for it on its own.

Reach for it when you have finished a logical change and want to save it cleanly: changes are staged or ready to stage, you have a sense of the commit message, and you want a last test check before the commit lands. If instead you are still in the middle of the work, keep going and call `/commit` when the slice is done.

For amending the last commit (typo fix, missing file, message correction), type `/commit` and confirm you want `--amend` mode.

## Prerequisites

Git must be initialised in the current project. The skill auto-detects which test tools are configured (package.json scripts, pytest, cargo test, go test, etc.).

## One-gate discipline

The skill's loop is deliberately rigid — test then commit, no skipping. This is not convenience; it is a discipline. A commit whose tests fail is not a commit at all. The gate exists so the next `git bisect`, code review, or deployment finds clean boundaries between working states. For very large changes that cannot pass all gates at once, break the work into smaller slices and commit each one; that granularity is the point.

The skill also detects unresolved merge conflicts and untracked files before proceeding, preventing common git mistakes.

## Where it fits

`commit` is a **closing step**: it comes at the end of any unit of work — a `/tweak`, a `/tdd` cycle, or a manual change. It is the last action before opening a PR or pushing a branch. When you are unsure which skill fits your situation, check the [README](https://github.com/yunsur/skills) for the full skill reference.
