# Example 2 · Reporting a failure (symptoms only)

From round 5 of the build (case C01). The tuned charge feel was at risk, and the agent was not told what caused the bug.

## Bad version

> "The game freezes after you release. I think the charge timer isn't being cleared, maybe a state machine leak — can you fix the timer logic? Also please don't reset my charge settings."

Why it fails: a cause guess ("timer", "state machine") steers the fix; "please don't reset my settings" is not checkable; nothing says how to verify.

## What was actually sent

```
[LOCK]
Do not change the charge-window parameters. They were tuned last round and are correct.

[TASK]
Bug: press and hold the water button, release — the game freezes permanently.
No error message appears. The page stops responding to input; the game cannot continue.

Steps: load preview → hold the button for about one second → release → try to move.

Already checked: reloaded the page, still reproduces.

[ACCEPT]
Fix it, then reply with the new build timestamp and a screenshot after release.
Don't tell me it's fixed; show the state after release.
```

## What happened

The agent diagnosed it itself: the charge had no independent timeout fallback. It added one and the tuned feel was untouched.

## The rule this shows

- Report what you see and how to make it happen again. Do not report why you think it happens.
- "Already checked" items are facts, not guesses. They stop the agent from re-walking your dead ends.
- Lock first, then describe. The lock is what keeps the fix from resetting tuned values.
