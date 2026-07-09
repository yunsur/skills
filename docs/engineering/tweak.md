Quickstart:

```bash
npx skills add yunsur/skills --skill=tweak
```

```bash
npx skills update tweak
```

[Source](https://github.com/yunsur/skills/tree/main/skills/engineering/tweak)

## What it does

`tweak` makes small, well-understood changes without any planning or grilling preamble. The defining constraint: if you cannot describe the change in one sentence before the skill starts, it is not a tweak — use a grilling skill instead. The skill assumes the outcome is clear, reads the current state, makes the minimal edit, verifies, and commits.

## When to reach for it

You invoke this by typing `/tweak` — the agent won't reach for it on its own.

Reach for it when the change is obvious and contained: text edits, config values, documentation fixes, single-line corrections — anything where the gap between "what is" and "what should be" is small enough that writing a spec would be wasteful. If the change touches more than three files or thirty lines, or if the requirements are fuzzy, use the full spec-driven workflow instead.

## Tight changes keep a codebase healthy

A tweak is the smallest unit of productive work — one focussed correction that keeps the codebase a little better than it was. The discipline is knowing when to stop — if "one more small thing" appears, resist it. Tweaks compound; scope creep undoes them.

## Where it fits

`tweak` is a **reach-for-it-anytime standalone**: you drop into it for a quick fix or adjustment, then drop back out. When the scope expands beyond a tweak, the skill tells you to switch to the appropriate workflow. When you are unsure which skill fits your situation, check the [README](https://github.com/yunsur/skills) for the full skill reference.
