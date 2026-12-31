# Example 4 · Acceptance and the deadline decision

Two moments from the same build: how "done" was checked, and what happened when the deadline arrived with a round still running.

## 4.1 Asking for an artifact instead of a status

Round 6: the backdrop had to look like an actual ink-wash mountain range. A 200-word description produced nothing usable. What worked: attach the reference image and say what to compare.

```
[TASK]
Replace the procedural backdrop with the attached reference image.
Compare the build against the attached image and list the differences you see.

[ACCEPT]
Screenshot of the build side by side with the reference.
[REGRESS]
Charge-and-release still works; the water marker is still visible.
```

Round 13 closed the same way: a panorama texture requested as a file on disk, which the agent produced by writing its own script. The artifact was the proof, not "done".

## 4.2 When a status word lies

The publish pipeline showed "configuring" and did not move for over ten minutes. A scheduled check script mis-read the page twice: once it scanned the bottom of the page and matched static text in a share panel, and once it used reply length as the completion signal and missed a 9-minute job that answered briefly.

The fix was to stop reading the page globally. The check anchors on the exact text of the message that started the round, and the final call is made on the artifact: a build timestamp or the live build.

## 4.3 Deadline: reserve first, then gamble with nothing

It was 23:22, the activity closed at 23:59, round 13 was still running, and the publish step had stalled twice. Round 10 had been submitted earlier (the rules allowed resubmission; the last submission wins), round 12 was verified and waiting.

What was done:

1. Publish the verified round 12 now and confirm the submission went through.
2. Give round 13 a deadline of 23:40.
3. At 23:27 round 13 finished. Publish it on top.
4. At 23:44 the panel stalled again. Stop there. A valid submission is already in.

The stalled panel turned out to be lying: the pipeline had completed the round-13 publish. But the decision did not need that luck — the fallback was already in place.

Note what "fallback" means: the latest **verified** version. After round 12 passed checking, it replaced round 10 as the fallback. The fallback moves forward.
