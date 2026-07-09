---
name: tweak
description: Small change — skip the full workflow, make tweaks directly. Use when the user wants one to three straightforward, well-understood changes.
disable-model-invocation: true
---

# Tweak

Make small, focused changes without going through the full spec → plan → implement workflow. A tweak is what it sounds like — you know exactly what to change and why.

## When to use

- Text changes: copy, labels, messages, comments
- Configuration adjustments
- Documentation updates
- Prompt tweaks
- Simple single-file fixes
- ≤3 straightforward changes with a clear outcome

**When NOT to use:** New features, multi-file refactors, architectural changes, ambiguous requirements, or anything that would benefit from a `/grill-me` session first.

## Process

1. **Understand** — read the current state, identify the exact files to touch. If the change isn't obvious, ask the user rather than guessing.

2. **Change** — make the adjustments one at a time:
   - Follow existing patterns in the file
   - Keep each change minimal and focused
   - No new files unless the tweak genuinely requires one
   - Prefer `/diagnosing-bugs` if the change is a bug fix that needs root-cause analysis

3. **Verify** — confirm correctness:
   - Run related tests if they exist and are quick
   - Check the output looks right
   - Verify no unintended side effects

4. **Commit** — run `/commit` with the changes. If `/commit` is not available, use a conventional commit message directly. Group all related changes into one commit.

## Rules

- No new features. If scope grows, stop and use `/to-spec` or the appropriate workflow instead.
- No new files unless genuinely necessary.
- Follow existing style, naming, and patterns.
- If the change touches more than 3 files or 30 lines, prefer the full workflow.

## Anti-Patterns

| Rationalization | Rebuttal |
|----------------|----------|
| "This text change is too small to verify" | Text changes break UX. Check the output. |
| "I'll add this small feature while I'm here" | Tweaks stay tweaks. Features need planning. |
| "A config change won't break anything" | Config changes break production. Verify anyway. |

## Output

A single commit with the tweaks applied.

## After

- For further small changes, use another `/tweak`.
- If the scope grew, use the skill that fits the actual task.
