# Example 3 · Incremental change with a lock-down clause

From rounds 9 and 10 of the build (cases C02, C03).

## Round 9: four features in one round

```
[LOCK]
Charge-window parameters (WINDOW_HALF, CHARGE_MS) and the charge function: do not touch.

[TASK]
Add four things to the current build:
1. a distant mountain backdrop
2. a marker where the charge will land
3. background music
4. 360° look-around

[ACCEPT]
Build timestamp + screenshots of each addition.

[REGRESS]
Check that charge-and-release, the water marker and the existing visuals still work.
```

Result: the additions landed. The charge-landing marker did not show. The cause: the new paper ground plane wrote to the depth buffer and hid the water marker — **a new feature broke an existing one**, and the agent did not report it. A person saw it in a screenshot.

## Round 10: fix the symptom the user found

The user played it and said the camera kept spinning after release.

```
[LOCK]
Don't touch anything except camera rotation. Charge feel and visuals stay as they are.

[TASK]
Bug: after 360° look-around, releasing the mouse leaves the view spinning.
It does not stop. Expected: stops within half a second of release.
The rotation sensitivity should come down to about 37° across the full screen width.

[ACCEPT]
Screenshots at t, t+0.5 s, t+1 s after release — the three frames must match.
```

The agent found the cause itself: each frame added an offset on top of the already-rotated camera, so error accumulated. Not a sensitivity problem — a coordinate-frame mistake. A guessed fix ("lower the sensitivity") would never have touched it.

## Lessons

- A regression checklist appended to round 9 would have caught the hidden marker one round earlier.
- Prescribing the cause in round 10 would have produced a cosmetic fix.
- "Fix it" with a locked scope, an observable target and an artifact to check works better than a diagnosis.
