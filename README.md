# DEAD ZONE: a zombie shooter built by a local AI agent

A complete first-person zombie survival shooter in **one HTML file** (107 KB), written, tested and debugged by an AI agent running **entirely on a single local GPU**. No cloud, no API bill, no external assets: every model, texture and sound is generated in code.

![Local inference monitor during the session](docs/monitor.png)

## Play it

- **Online:** enable GitHub Pages (*Settings → Pages → Deploy from branch → `main` / root*) and open `https://<your-user>.github.io/<repo>/`.
- **Locally:** `python3 -m http.server 8734`, then open `http://localhost:8734/`. Opening the file with `file://` may block ES modules in some browsers.
- Three.js 0.160 is loaded from the jsDelivr CDN, so you need an internet connection.

**Controls:** WASD or ZQSD to move, mouse to look, Shift to sprint, Space to jump, left click to shoot, R to reload, F for the flashlight, 1-4 to switch weapons, E at the distributor, Esc to pause.

## What's in the game

- Waves of zombies that chase the player, avoid obstacles and take extra damage from headshots
- Four weapons (rifle, SMG, shotgun, sniper), each with its own viewmodel, recoil, ammo store and sound
- A **weapon distributor** kiosk in the arena: you *spend kills* to unlock guns (SMG 20, shotgun 35, sniper 60)
- Health and ammo pickups that drop from kills and spawn on the field
- A night arena with fog, moon, flickering street lamps, mist, cover props, sandbags, drums, pallets and ember particles
- Procedural WebAudio for every sound effect
- Pause and resume flow that survives Esc and pointer-lock loss

## The setup and the numbers

| | |
|---|---|
| GPU | NVIDIA GeForce RTX 3090, 24 GB |
| Model | `qwen4-35b-a3b-ud-q4_k_xl` (mixture-of-experts, 4-bit quant) |
| Context window | 256K tokens |
| Decode speed | **155.6 tokens/s** average (min 22.9, max 273.9) |
| Prefill speed | **2,782 tokens/s** average (min 31, max 4,963) |
| Prompt size per request | ~87K tokens in, ~2.4K out (average) |
| Prompt reuse | **95%** |
| Experts cached in VRAM | 7,395 (14.4 GB), with 49.6 of 61 GB system RAM in use |
| GPU temperature | 36 °C when the screenshot was taken |

How to read these numbers:

- They come from the monitor screenshot above, which counts **1,018 requests since 11:31** that day. That includes work other than this build.
- The build itself ran from about 15:45 to 17:14 (local time) and is in `session/`: 311 messages, 128 assistant turns, 174 tool results.
- Decode speed is a run average over the whole window, not a benchmark.

## How it was built: the delegation loop

One prompt plus a short `AGENTS.md` that tells the lead agent *when* to delegate and *when not to*. The lead agent kept the shared-state core (game loop, player, weapons, waves, shop) and delegated four isolated modules to sub-agents, each in its own file with a strict interface.

![The delegation loop](docs/delegation-loop.svg)

Each step in the diagram is tied to the exact line of the prompt or of `AGENTS.md` that stipulates it, plus the evidence in the session log. Details and the four sub-agent briefs are in [`docs/delegation-loop.md`](docs/delegation-loop.md).

### What the sub-agents built

| Module | Sub-agent task | Time |
|---|---|---|
| `SFX` (audio) | Procedural WebAudio sound effects | 89 s |
| `zombieAssets` | Zombie model factory and walk animation | 89 s |
| `GraphicsFX` | Sky dome, moon, lamps, cover props, mist | 374 s |
| `DetailFX` | Sandbags, drums, pallets, debris, embers | 138 s |

All four finished on the first attempt. After integration the lead agent deleted the `parts/` folder, so the shipped game is a single file.

### Lessons

1. **A short rulebook beats prompt tweaking.** The most useful rules were "delegate only isolated modules with a clear interface" and "never trust a report blindly: open the file, run the game, read the console".
2. **Briefs must be self-contained.** Sub-agents start blank. Every brief carried the exact interface, file path, hard constraints (single file, no external assets, draw-call budget, spawn area kept clear) and a definition of done (`node --check` exits 0).
3. **Keep shared state with the lead.** Pickups, weapons and the shop touch player, HUD and loop, so the lead wrote them itself.
4. **Test headlessly, with a debug hook.** A `?debug` URL flag exposes game internals so the agent could drive and measure the game in a headless browser, then check screenshots with a vision tool.
5. **Human feedback stays in plain language.** Three bug reports (ZQSD movement twice, Esc not resuming) were enough to steer the fixes.

## Repository layout

```
├── index.html                      the game (single file)
├── AGENTS.md                       the delegation rules given to the lead agent
├── prompt/initial-prompt.md        the one prompt that started the build
├── session/
│   ├── transcript.md               readable condensed transcript
│   └── session-log.redacted.json   full raw session export (user name removed)
├── docs/
│   ├── delegation-loop.svg / .png  the annotated loop diagram
│   ├── delegation-loop.md          step table, sub-agent briefs
│   └── monitor.png                 inference monitor screenshot
└── LICENSE                         MIT
```

## Reproduce it

1. Run a local model with tool calling and an agent runtime that supports sub-agent delegation (this session used the Hermes agent with a `delegate_task` tool).
2. Put `AGENTS.md` in an empty working directory.
3. Send the text from `prompt/initial-prompt.md`.

Results will differ from run to run.

## Known limitations

These come from the agent's own final reports, not from an independent audit:

- Single-layer wooden pallets are walkable and not solid (a deliberate choice).
- The shop layout was verified at 1280×800 only.
- Zombies are not instanced meshes, so late waves may be heavy on weak GPUs.
- Pointer lock is required to aim and shoot, so the game does not work inside iframes that forbid it.
- No automated test suite: verification was scripted browser checks run during the session.

## About the session files

`session/session-log.redacted.json` is the raw export from the agent runtime, with the local user name replaced by `user`. It contains the agent's reasoning traces and tool outputs. Message numbers quoted in the docs (`#102`, etc.) are 0-based indexes in its `messages` array.

## License

MIT, see [LICENSE](LICENSE).
