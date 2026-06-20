# Grok — Purria Skills Workspace

This repository wires Grok to the **Purria Skills Council** — 125 agent skills for Farming in Purria (game + novel) and general worldbuilding/concept-art work.

## Skills location

```
skills/purria-skills/          # git submodule → github.com/ccalebcarter/purria-skills
.claude/skills → skills/purria-skills/.claude/skills   # Grok discovery symlink
```

Each skill lives at `skills/purria-skills/.claude/skills/<category>/<skill-name>/SKILL.md`.

Categories: `advisory/`, `creative/`, `engineering/`, `quality/`, `utility/`, `workflow/`.

## How to use skills

1. **Automatic** — Grok matches your request against each skill's `description` and invokes the right one.
2. **Explicit** — Name the skill: *"use `worldbuilding-foundations` to start"* or *"run `concept-art-pipeline`"*.
3. **Read first** — When a skill applies, read its full `SKILL.md` and follow it exactly.

## Session defaults

- Invoke `using-superpowers` at the start of non-trivial work — it governs skill discovery and invocation.
- For complex multi-step tasks, use `planning-with-files` or `writing-plans` → `executing-plans`.
- For Purria canon work, prefer project-specific advisory skills (`world-architect`, `amber-science-advisor`, etc.) over generic worldbuilding skills unless starting fresh.
- For new worlds (non-Purria), chain: `worldbuilding-foundations` → domain skills → `worldbuilding-failure-modes` → `world-to-art-bridge` → `concept-art-pipeline`.

## Updating skills

```bash
git submodule update --remote skills/purria-skills
```

After cloning this repo:

```bash
git submodule update --init --recursive
```