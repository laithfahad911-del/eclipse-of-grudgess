# Combat Lab V3 — Engineering Report

## Scope and preservation
- Built as a separate file: `prototype/arena/index-v3.html`.
- V1 and V2 source files were preserved.
- The currently live Mable build was not changed or republished.
- No asset-generation credits were used.
- No genuine subagent/delegation runtime was available in the connected tools; the investigation and integration were therefore performed sequentially by the lead workflow.

## Baseline defects found
1. The mobile CSS hid the entire desktop enemy panel, which also contained the enemy health bar. Mobile players therefore had no visible enemy health.
2. Player hit detection used a narrow forward/range check, but attacks did not acquire the nearby target or close distance. The initial combatants were 6.6 world units apart, so early attacks routinely missed.
3. Player attack motion was derived from the remaining attack timer and the blade itself barely moved, making the attack hard to read.
4. Enemy windup rendered a constant attack pose. The pose's sine term was effectively static, and the enemy had no separate strike phase or forward movement.
5. The parry window was short and was not paired with a readable enemy telegraph/impact sequence.
6. Ren and Rio were mostly cosmetic swaps. Rio's abilities damaged without a distinct control effect or clear success feedback; swapping was blocked during an active attack.

## Implemented in V3
- Added a mobile enemy-health panel and synchronized it with the desktop health display.
- Added attack-time target facing and a short forward commitment, plus a tuned opening distance and reach.
- Added normalized attack progress for player arm/blade motion and a distinct heavy-attack timing.
- Added enemy states: approach, windup, strike, recover, stagger and dead.
- Added a visible windup pose, a moving strike/lunge, one-time impact resolution and readable recovery/stagger feedback.
- Added a timed parry window and a successful parry counter that staggers and damages the enemy.
- Added combatant separation to prevent the player and enemy occupying the same space.
- Ren now has a forward dash strike and a close-range heavy finisher.
- Rio's thread ability damages and snares the enemy; the ink burst deals a separate area-range hit and snare. Successful uses now display feedback.
- Character swapping is no longer blocked merely because an attack animation is active.

## Verification performed
- Mable mobile playtest: passed; WebGL booted, no startup errors, no blank screen, touch listeners detected, gameplay content detected.
- Mable desktop playtest: passed; WebGL booted, no startup errors, keyboard listeners detected.
- Mobile smoke run observed a successful katana hit and enemy stagger.
- Desktop smoke run observed the enemy telegraph, enemy hit feedback, player damage feedback and enemy stagger.
- Isolated Mable test observed Rio's ink-burst feedback and enemy stagger.
- Isolated Mable test observed the successful-parry message and enemy stagger.
- Performance samples were generally around 16.7 ms p50 / 16.8 ms p95, but occasional frame gaps occurred. This is not a guarantee of performance on every phone.

## Not yet verified / remaining
- Visual quality and animation readability were not measured by the automated tester; screenshots were generated but not available for direct inspection in this workflow.
- No human hands-on test has been performed on the user's TECNO phone.
- Detailed timing, hitbox fairness, touch ergonomics and combat feel still require the creator's hands-on playtest.
- Full combat completion and all Rio ability edge cases need additional manual testing.
- Mable's smoke run did not consistently reach a natural round-end event; round-end behavior needs a dedicated manual test.

## Release state
- V3 is saved in GitHub but not published to Mable.
- Existing live Mable link remains on the previous build until the creator tests and explicitly approves an update.
