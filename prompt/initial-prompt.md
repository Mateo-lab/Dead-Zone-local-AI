# Initial prompt

Sent as-is to the lead agent (Hermes, local model). It references `AGENTS.md` for the delegation rules.

```text
You are an expert game developer. Build a complete first-person zombie survival
shooter that runs in the browser, as a SINGLE file `index.html` in the current
directory, using Three.js loaded from a CDN (@url:`https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js`
via an importmap). No build step, no external assets: everything (models,
textures, sounds) must be generated procedurally in code.

REQUIREMENTS
1. Player: first-person camera, WASD movement, mouse look (Pointer Lock API),
   Shift to sprint, Space to jump, collision with walls/obstacles.
2. Weapon: hitscan pistol or rifle with raycasting, left click to shoot, R to
   reload, ammo counter, muzzle flash, recoil animation, procedural gunshot
   sound (WebAudio).
3. Zombies: built from simple primitives (boxes/capsules) with a basic walk
   animation. They spawn around the map edges, chase the player, and attack on
   contact. Add simple obstacle avoidance. Headshots deal extra damage.
4. Waves: each wave spawns more and slightly faster zombies. Show wave number,
   zombies remaining, score.
5. HUD: health bar, ammo, wave, score, crosshair, damage vignette (red flash
   when hit).
6. World: a flat arena with fog, dim lighting, a few buildings/crates/trees as
   cover, a dark sky. Add a flashlight (SpotLight attached to the camera).
7. Game states: start screen ("Click to play"), game over screen with final
   score and restart button.
8. Performance: target 60 FPS. Use instancing or shared geometries/materials,
   and remove dead zombies from the scene.

PROCESS (important)
- First, write a short plan (max 15 lines) listing the architecture and
  the interface of each module (function names, parameters, return values).
- Build the game in stages, one module at a time, and delegate independent
  modules to subagents according to the delegation rules in AGENTS.md.
- The final index.html must be complete and runnable: no placeholders like
  "// TODO" or "rest of the code here".
- When done, open the game, check the browser console for errors, fix them,
  and give me a list of the 5 most likely remaining bugs.
- Use clean, commented code split into sections: setup, input, player, weapon,
  zombies, waves, HUD, game loop.
```
