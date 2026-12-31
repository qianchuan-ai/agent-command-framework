# From a Prompt to a Product: 13 Rounds of Building a 3D Ink-Wash Game with an AI Agent

**Attribution note.** This case is written from dated round logs kept during one build on 2026-12-08 (see `references/casebook.md`). Two limits should be read before anything else:

- The logs do not contain full conversation transcripts. They record decisions, what was sent, what came back, and what broke. Where the record is silent we say so. No dialogue has been reconstructed to sound real.
- Rounds 1–4 and 7–8 are summarised here only at the level the logs keep them.

---

## 1. Initial goal

Build a small playable 3D game in one evening on a conversational web build platform, and submit it before a community activity closed at 23:59. The visual style was ink-wash. The core interaction: press and hold on the water to charge a push, release to send it.

The agent was a web platform that builds and publishes an app from chat. There is no local repo, no terminal, no skills folder.

## 2. Constraints

- **Time.** One evening, one deadline, publishing had to finish before 23:59.
- **No code review.** The build could only be judged in the preview, by playing it.
- **No local artifacts.** No files, no git, no tests. Verification had to happen through preview screenshots and through the platform's build states.
- **Unreliable transport.** Attachments were going to be dropped without notice.
- **The form factor.** Tuned feel (charge timing, camera sensitivity) cannot be judged from screenshots. It has to be played.

## 3. Where the rounds actually went

The logs list these rounds. Rounds without a detail line are where only the outcome was recorded.

| Round | What changed | Recorded outcome |
| --- | --- | --- |
| 1 | First version: 3D stream scene, hold-to-charge interaction | Playable |
| 2–4 | Tuning the charge feel and visuals | Tuned values became the ones that later had to be locked |
| 5 | Fix: release leaves the game frozen | Symptom-only report; agent found the missing timeout fallback (C01) |
| 6 | Backdrop replaced with a supplied reference image | Image supplied after a 200-word text brief produced a backdrop one tier worse |
| 9 | Four additions: distant mountain, charge-landing marker, background music, 360° look-around | Four landed; the new ground plane hid the existing marker (C03) |
| 10 | Camera keeps spinning after release | Root cause was error accumulation per frame, not sensitivity (C02) |
| 11 | Artwork round; two banner images attached | Attachments dropped silently; agent painted a procedural substitute and left a swap interface (C04, C05) |
| 12 | Replace the procedural backdrop with the real image | 10 minutes, against 38 minutes for the first pass |
| 13 | 360° panorama texture, music fix | Agent wrote its own script to generate the texture |

## 4. Failure cases

Three types, all first-hand.

### 4.1 New work hides old work (round 9)

The charge-landing marker stopped showing after the round-9 additions. The cause was in the new layer: the new ground plane wrote to the depth buffer and drew over the water-level marker. The agent did not report it; a person found it in a screenshot.

The loop had no regression step in round 9. That is the change it produced: every round now ends with an itemised checklist of existing features.

### 4.2 The agent's own explanation was wrong, and the wrong answer was plausible (round 10)

The user reported the camera kept spinning after release. The obvious reading is "sensitivity too high". The agent, given only the symptom and a locked scope, found the real cause: each frame added an offset to the already-rotated camera. Had the instruction been "lower the sensitivity", the spin would have remained.

### 4.3 Status signals lied twice

During a long round, a check script decided whether the agent had finished.

- First attempt scanned the bottom of the page and matched static text in a share panel. It reported "done" while the build was still running.
- Second attempt anchored on the agent's message but used reply length as the signal. The agent had been told to keep replies short; a 9-minute job finished with too few characters and was reported as still running.

A third signal, the publish panel, said "configuring" for over ten minutes in two different attempts. In one case the pipeline had already completed the publish behind the stalled panel.

The conclusion was not "find a better status word". It was: the only trustworthy evidence is the artifact — a build timestamp, the live build, the file on disk.

### 4.4 Transport dropped two files without an error (rounds 11–12)

Two images were attached in round 11. The agent received only the text. It spent 38 minutes painting a procedural substitute. Round 12 re-sent the pictures, and only one arrived. The rule that came out of it: look at the input field and confirm the filename is there before pressing send. One of the two images (the willow) was given up and kept as code-drawn branches rather than waiting again on a channel that had now dropped it twice.

## 5. Changes that came from evidence

| Evidence | Change to the method |
| --- | --- |
| Round 5: a cause guess would have steered the fix | Report symptom + repro; list what you ruled out, never what you think caused it |
| Round 9: new feature hid old feature | Regression checklist appended to every round |
| Round 10: "lower the sensitivity" would have been a false fix | State the observable outcome, lock the scope, do not prescribe the cause |
| Rounds 11–12: silent drops | Confirm attachment before sending; stop relying on a channel that failed twice |
| Round 12: swap took 10 min vs 38 min | Ask for a swap-ready interface in the round that creates the placeholder |
| Publish panel stalled at 23:22 | Check the rule, publish the verified version first, then keep iterating |
| Polling script misread twice | Judge on artifacts; do not scan global status words or reply length |

## 6. Regression

Before round 9 there was no regression step. After round 9, each round carried a fixed list: charge feel, water marker visibility, background music, view control. Two failures in the same window — a hidden marker, then a touchy camera — show the limit of the list: it catches the things you remembered to write down. Anything new the round added has to be checked by playing it.

## 7. Final artifact

The submission closed with an earlier verified version already in place, and round 13 published on top of it when it arrived at 23:27. The last version was a playable 3D ink-wash stream scene with hold-to-charge interaction, 360° look-around, background music and a generated panorama texture — built in 13 rounds within one evening, on one conversational web platform, with no local repository.

## 8. What we would do differently

- Put the fallback in place before the pressure: an earlier submission would have made rounds 11–13 calmer.
- Keep a small written record after each round. The logs that produced this case were kept during the build, which is the only reason the failure records are usable.
- Test the transport on a small file first. Two lost images cost 40 minutes on a night with a deadline.
- Write the regression list in the same round a feature first appears, not after it breaks.

## Reproducing this case

The method extracted from it is in `SKILL.md`. The raw case cards are in `references/casebook.md` (C01–C09, three failures). The held-out decisions are in `references/holdout.md`. The evaluation of the skill written from it is in `FIDELITY.md`.
