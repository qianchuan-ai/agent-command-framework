# Example 1 · First instruction (setup round)

The opening round carries the most structure, because everything later is an increment on it.

**Context**: a 3D ink-wash scene on a conversational web build platform. Round 1 of 13.

## What was sent

```
[TASK]
Build a small 3D browser scene in ink-wash style: a stream you look at in first person.
Press and hold to charge a push on the water; release to let it go.
Won = it loads without errors, the water is visible, and the charge-and-release works
on a desktop browser.

[LOCK]
This is round 1; nothing is tuned yet.

[ACCEPT]
When done, reply with the preview link and three screenshots: default view, charging,
after release.

[REGRESS]
No previous features yet.
```

## Why it is written this way

- "Won" is an observable state, not an adjective. The agent chooses how to build it.
- Acceptance asks for artifacts (preview link, screenshots), not a status word.
- No implementation is prescribed. The agent's own approach is allowed to surprise you.

## After round 1

Whatever the agent delivers, open the preview yourself before round 2. The things you will tune from here on are the things you must lock from round 2 onward.

Source: first round of the 13-round build described in `CASE_STUDY.md`. Exact prompt text is reconstructed from the round log to show the structure; the project details match the record.
