# The delegation loop, step by step

![Loop diagram](delegation-loop.svg)

Two files governed the whole run: [`prompt/initial-prompt.md`](../prompt/initial-prompt.md) (what to build, and the process to follow) and [`AGENTS.md`](../AGENTS.md) (when and how to delegate). The table maps each step to the line that stipulates it. Quotes are verbatim. `#n` is a 0-based message index in `session/session-log.redacted.json`.

| # | Step | Who | Stipulated by | Evidence in the session |
|---|---|---|---|---|
| 0 | Rules set | Human | Prompt: "delegate independent modules to subagents according to the delegation rules in AGENTS.md" | #0 |
| 1 | Plan with interfaces | Lead | Prompt: "write a short plan (max 15 lines) listing the architecture and the interface of each module" | #3: 11-point plan |
| 2 | Split: delegate or keep | Lead | AGENTS.md `DELEGATE WHEN` / `DO NOT DELEGATE` | #102: pickups kept (shared state), graphics delegated |
| 3 | Brief and fan out | Lead | AGENTS.md `HOW` 1-3: blank context, one file per sub-agent, parallel `tasks=[...]` | 3 `delegate_task` calls, 4 sub-agents |
| 4 | Isolated work | Sub-agents | AGENTS.md `HOW` 4-5: inherited tools, no questions, structured report | 4 of 4 completed first try |
| 5 | Integrate | Lead | AGENTS.md `AFTER`: "Integrate the pieces yourself, fix interface mismatches" | #56: 4 fixes |
| 6 | Verify | Lead | Prompt: "open the game, check the browser console for errors". AGENTS.md: "Never trust a report blindly" | 39 `browser_exec`, 15 `vision_analyze` |
| 7 | Fix or re-brief | Lead | AGENTS.md: "If a subagent fails twice on the same task..." | Never triggered |
| 8 | Learn | Lead | *Not in the prompt* (agent runtime behaviour) | 5 `skill_manage` patches |
| 9 | Next iteration | Human | n/a | #59, #69, #79, #101 |

## The four sub-agent briefs

Every brief followed the same pattern, which is the part worth copying:

1. **Goal:** one file, one sentence, with a definition of done ("file exists, `node --check` exits 0, interface exactly as specified").
2. **Hard constraints:** plain ES2020, no imports/exports, no external assets, pasted verbatim into the page's module script.
3. **Exact interface:** the single top-level `const` and its method names.
4. **Budgets and safety rules:** draw calls, lights, no shadows, spawn area kept clear, never remove existing scene objects.
5. **Report format:** what changed, what was tested, open issues.

| Module | File | Interface | Key rules in the brief | Result |
|---|---|---|---|---|
| Audio | `parts/audio.js` | `SFX.{init, shoot, dryFire, reload, growl, die, hurt, waveStart, hitmark}` | No DOM, silent no-op when audio is blocked (headless safe) | 89 s, 8 API calls |
| Zombies | `parts/zombies.js` | `zombieAssets.{initZombieAssets, createZombie, animateZombie}` | Shared geometries/materials, parts tagged for headshot detection | 89 s, 8 API calls |
| Graphics | `parts/graphics.js` | `GraphicsFX.{enhance, update}` | ≤ 40 extra draw calls, no shadows, push colliders for every solid prop, keep radius 8 clear | 374 s, 15 API calls, worst case 37 draw calls |
| Detail | `parts/detail.js` | `DetailFX.{enhance, update}` | ≤ 25 extra draw calls, seeded RNG, `enhance` idempotent, 1.2 m collider clearance | 138 s, 12 API calls, 7 draw calls |

The lead then pasted each module into `index.html` (sections 2, 2b and 2c), called `enhance()` once after the world was built and `update()` every frame, and tested the whole game again before the next step.

## What the lead kept for itself, and why

The core game loop, player, weapons, waves, HUD, pickups and the weapon shop. All of them read or write shared state (`player`, `weapon`, `state`), which is exactly what `AGENTS.md` lists under `DO NOT DELEGATE`. The only multi-module feature that was split, graphics, was written against an interface that touches the world only through `scene`, `colliders` and `solidMeshes`.

## What was not in the prompt

The agent also saved what it learned into a reusable skill (`browser-game-dev`) after several bugs. Examples: stub `requestPointerLock` in headless tests, keep a `?debug` hook that exposes every update function, use a lit material for ground overlays so lamp light is not muted. This came from the agent runtime, not from the prompt or `AGENTS.md`, so it is marked as emergent in the diagram.
