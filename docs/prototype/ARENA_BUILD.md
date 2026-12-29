# Arena Prototype — Build and Verification Record

## Scope
A first browser-playable 3D combat arena for Eclipse of Grudges. This is a systems prototype, not a production-ready character or environment build.

## Runtime
- Single-file browser build: `prototype/arena/index.html`
- Rendering: native WebGL 1 with procedural geometry and shader lighting; no external asset downloads or paid generation.
- Target: desktop and mobile browsers.
- World: enclosed charcoal-stone arena, eclipse-dark lighting, restrained crimson ring and accents.
- Characters: procedural placeholder silhouettes for Ren and Rio; not the final approved Meshy models.
- Enemy: one arena guardian with approach, wind-up, attack, recovery, stagger and defeat states.

## Implemented controls
### Desktop
- WASD / arrow keys: move
- J: light attack
- K: heavy attack
- F: parry
- Space: dodge
- Q: switch Ren / Rio, including during an active attack
- 1 / 2: current character abilities
- Mouse left / right: light / heavy attack
- Drag mouse: camera orbit

### Mobile
- Left virtual stick: movement
- On-screen buttons: light, heavy, parry, dodge, switch, ability 1 and ability 2

## Combat foundation
- Light and heavy attacks use distinct commitment, stamina costs, cooldowns and one-hit-per-swing windows.
- Dodge spends stamina and grants a short evade window.
- Parry has a short active window; a successful read staggers the guardian and creates a counter opportunity.
- Ren and Rio have different movement regeneration and ability effects.
- Switching preserves the encounter and combo state.
- Guardian AI uses readable approach, wind-up, attack, recovery and stagger states.
- Health and stamina are surfaced in the HUD.

## Verification
Mable server-side browser checks:
- Desktop: passed; WebGL renderer detected; no startup errors; keyboard input detected.
- Mobile: passed; WebGL renderer detected; touch input detected; no blocking layout issues after safe-area adjustments.
- Latest mobile performance sample: p50 16.7 ms, p95 16.8 ms, maximum observed frame gap 66.7 ms, slow-frame share 1.09%. This is a short test sample, not a guarantee of 60 FPS on every device.
- Visual quality was not independently judged from screenshots in this run.

## Known prototype limits
- Character and guardian meshes are procedural placeholders, not final character assets or animation rigs.
- Motion is procedural; production animation clips are not integrated.
- Physics are lightweight custom movement and arena bounds, not a full rigid-body simulation.
- One enemy and one arena only; no progression, save system, lock-on, camera collision, or full combo tree.
- The arena uses no third-party art assets. No asset license dependency was introduced.

## Next engineering priorities
1. Add character-specific locomotion and attack animation states.
2. Replace placeholders with approved, exportable GLB character assets.
3. Improve collision response and camera obstruction handling.
4. Add enemy telegraph visuals, hit reactions and combat telemetry.
5. Run longer device-specific performance and input tests.
