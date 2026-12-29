# Combat Foundation

## Objective
Create a responsive combat sandbox that proves the core interaction between Ren, Rio, enemies, and the player before expanding to full production.

## First playable slice
- A controllable player character with reliable movement and camera behaviour.
- A small test arena with clear spatial boundaries.
- One basic enemy with readable approach, attack, recovery, and defeat states.
- A clear health and damage feedback loop.
- A basic attack and a defensive response.
- Character switching between Ren and Rio, initially with a small, testable move set.

## Combat principles
### Ren
Ren's combat identity is precision, timing, footwork, and deliberate swordsmanship. His actions should communicate commitment and control rather than frantic animation speed.

### Rio
Rio's combat identity is fluidity, ink-based reach, unusual movement, and ability-driven pressure. His actions should feel distinct from Ren instead of being a cosmetic variation.

### Switching
Switching should be reliable, readable, and quick enough to support expressive combinations. It must not break input state, camera control, enemy targeting, or combo tracking.

### Enemy behaviour
Enemies should telegraph intent, respond consistently to player actions, and create pressure through behaviour. Avoid difficulty based mainly on excessive health or sudden damage spikes.

## Validation checklist
- Movement matches animation timing and has predictable acceleration/deceleration.
- Attacks have readable startup, active, and recovery phases.
- Hit reactions communicate impact without excessive interruption.
- Defensive timing produces consistent outcomes.
- Switching does not lose control or corrupt combat state.
- Enemy state transitions are reproducible and understandable.

## Non-goals for the first slice
No large open world, follower army, complex progression tree, or large enemy roster until the foundation is proven.
