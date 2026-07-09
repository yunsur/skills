---
name: commit
description: One-click commit with lint + test + conventional commit message. Manual only — never auto-triggered.
disable-model-invocation: true
---

# Commit

Commit changes with quality checks and a well-structured conventional commit message.

> **Manual only** — must be explicitly invoked. Never auto-trigger from other workflows.

## Input

`$ARGUMENTS` — optional. If provided, used as the commit message directly (skip auto-generation). Supports multi-line messages with `type(scope): subject\n\nbody`.

## Process

1. **Check git state** — `git status`:
   - If nothing is modified or staged, stop.
   - If there are unresolved merge conflicts (`both modified`), stop and report.
   - If there are untracked files, list them and note they won't be included unless staged.
   - Show `git diff --stat` (unstaged) and `git diff --cached --stat` (staged) so the user sees the full picture.

2. **Stage**:
   - If changes are already staged, show the staged set and confirm with the user.
   - If nothing is staged, present the modified files grouped by logical concern. Ask the user which group to commit, or confirm that all changes belong together. Never auto-stage everything — the user chooses the boundary.
   - If `$ARGUMENTS` was provided and nothing is staged, stage all modified files (the user has already signalled intent).

3. **Test** (if configured):
   - `package.json` → `npm test`
   - `pytest` / `unittest` detected → run the test framework
   - `Cargo.toml` → `cargo test`
   - `go.mod` → `go test ./...`
   - If no test tool detected, skip.

4. **If tests fail** — stop and report the failure. Do not commit.

5. **Commit message**:
   - If `$ARGUMENTS` is non-empty, use it directly as the commit message.
   - Otherwise, analyze `git diff --cached` to determine type, scope, and subject, then auto-generate.
   - Show the user the final message and ask for confirmation before committing.

6. **Commit** — `git commit -m "$message"`. If the user wants to amend the last commit instead (e.g. fixing a typo in the last commit message), support `--amend` with `--no-edit` or a new message.

7. **Show result** — `git log --oneline -1`.

## Conventional Commit Format

```text
type(scope): subject

* change 1
* change 2
```

- **type:** `feat` | `fix` | `docs` | `style` | `refactor` | `test` | `chore`
- **scope:** derived from changed file paths (omit when ambiguous)
- **subject:** ≤72 characters, imperative mood, no period

### Type Rules

- **feat**: new file or functionality
- **fix**: bug fix, error handling, correction
- **refactor**: restructure without behaviour change
- **docs**: only markdown or comment changes
- **test**: only test file changes
- **chore**: config, deps, CI, tooling
- **style**: formatting, whitespace, lint fixes


### Message Language

Use Chinese or English based on project context and user habits:

- If the existing commit history is consistently in one language, match it.
- If the project is primarily Chinese (README, comments, team), use Chinese.
- If the project is primarily English or international, use English.

### Scope Detection

| Changed files | Suggested scope |
|---------------|----------------|
| `src/**/*.js`, `src/**/*.ts` | `core` |
| `package.json`, `biome.json`, `tsconfig.json` | `deps` or `config` |
| `*.md`, `docs/**` | `docs` |
| `test/**`, `*.test.*`, `*.spec.*` | `test` |
| `Dockerfile`, `docker-compose.*`, `.github/**` | `ci` or `infra` |
| Mixed / unclear | omit scope |

## Rules

- Never commit with failing tests.
- One logical change per commit.
- Do not mix unrelated files just because they are already modified.
- Stop and ask if the commit message would be ambiguous or empty.
- This skill is manual only — never auto-triggered.
- Prefer creating a new commit over amending if the changes are non-trivial or the commit has been pushed.

## --amend Mode

If the user wants to amend the last commit:

1. Confirm the change is small (typo fix, missing file, message correction).
2. Check that the last commit hasn't been pushed (`git log --oneline origin/HEAD..HEAD` should be non-empty; if empty, warn that amending a pushed commit rewrites history).
3. Stage the additional changes or prepare the new message.
4. Run tests.
5. If tests fail, stop. Do not amend.
6. Amend: `git commit --amend [--no-edit | -m "$message"]`.

## Verification

- [ ] No unresolved merge conflicts
- [ ] Staged changes represent one logical change
- [ ] Tests pass (if configured)
- [ ] Commit message follows conventional commit format
- [ ] One logical change per commit
- [ ] Result shown to user

## Output

A single commit with a validated message and passing quality gates.

## After

Continue with the next task, push the branch, or open a PR.
