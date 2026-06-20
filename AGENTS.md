# Grok — Purria Skills Workspace

This repository wires Grok to the **Purria Skills Council** for building **Farming in Purria** — a playable demo with production-level custom assets and beautiful visuals.

## Skills location

```
skills/purria-skills/          # git submodule → github.com/ccalebcarter/purria-skills
.claude/skills → skills/purria-skills/.claude/skills   # Grok discovery symlink
```

Each skill: `skills/purria-skills/.claude/skills/<category>/<skill-name>/SKILL.md`

**Visual authority:** `skills/purria-skills/DESIGN.md` — read FIRST before any art or UI work.

## Demo Build Playbook (start here for the new build)

### 1. Lock scope
Run **`purria-demo-scope`** — asset manifest, stack decision, week sequence.

**Default stack:** `vanilla-diorama-frontend` + `instruction-stack-architecture` (baked art + live SVG, no framework).

**Alt stack:** React + PixiJS via `pixijs-game-engine` only if particle/camera needs demand it.

### 2. Read first (in order)
1. `skills/purria-skills/DESIGN.md`
2. `skills/purria-skills/.claude/skills/workflow/purria-demo-scope/SKILL.md`
3. `skills/purria-skills/.claude/skills/workflow/game-incubator/SKILL.md` (Phase 4–5)
4. `skills/purria-skills/docs/audits/2026-06-20-demo-build-readiness-audit.md`

### 3. Mandatory skill chain (do not skip)

```
purria-demo-scope
  → purria-art-director (style anchor)
  → asset-pipeline-router (generate + GRADE_WARM)
  → web-asset-integration (integrate)
  → purria-scene-compositor (assemble frame)
  → vanilla-diorama-frontend (view layer)
  → purria-motion-design (ambient life)
  → game-feel-advisor (juice)
  → steam-visual-qa (SHIP/HOLD — must SHIP)
  → playtest-analyst (3 externals, visual-first)
  → deploy-and-ship (static host)
```

### 4. Production bar
- Stranger plays 10 min, understands game, wants more
- `steam-visual-qa` SHIP on all core screens
- 7 store screenshots pass 10/10 gate
- ≥2 ambient motion loops; themed cursor (6 states)
- Initial load <500KB (vanilla) or 60fps @ 1080p (PixiJS)

### 5. Model routing (June 2026)
| Task | Model |
|------|-------|
| Backdrops / environments | `gemini-3-pro-image-preview` |
| Tiles / fast iteration | `gemini-3.1-flash-image-preview` |
| Transparent sprites | `gpt-image-1.5` |
| Icons | Recraft V4 |

**Avoid:** Imagen 4 (Aug 2026 shutdown), `gemini-2.5-flash-image` (Oct 2026), DALL-E (deprecated).

### 6. Token rules
On conflict: `DESIGN.md` > `purria-type-and-icon-system` > `purria-art-director`  
Never use pure `#ffffff` / `#000000` in game UI.

## Session defaults

- Invoke `using-superpowers` at session start for non-trivial work
- Complex tasks: `planning-with-files` or `writing-plans` → `executing-plans`
- Purria canon: use project-specific advisory skills (`world-architect`, `amber-science-advisor`)

## Updating skills

```bash
git submodule update --init --recursive
git submodule update --remote skills/purria-skills
```

After clone:
```bash
git submodule update --init --recursive
```