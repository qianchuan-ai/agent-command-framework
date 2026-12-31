---
name: agent-command-framework
description: |
  Agent Collaboration Loop (ACL) — a method for steering any conversational AI agent through multi-round product development. Use when the user is iterating with an agent across rounds and hits one of these: the agent breaks what already worked ("fixed A, broke B"), resets parameters that were already tuned, reports "done" when the artifact says otherwise, silently drops attachments, leaves a deadline decision between an unfinished round and a working fallback. Covers web build platforms (Lovable, Bolt.new, v0, Replit Agent, Trae SOLO), desktop agents (WorkBuddy, DeepSeek Harness), CLI coding agents (Claude Code, Codex), and IDE agents (Cursor, Qoder). Also triggers on: "how should I instruct Claude Code / Codex / Cursor", "agent iteration workflow", "agent commander lens". Chinese triggers: 指挥agent、给agent下指令、agent改A坏B、agent迭代怎么做、Claude Code怎么下指令、用agent指挥官的视角. Do not trigger on general coding questions or single-turn chat.
metadata:
  type: skill
  version: "3.0"
  source: "Distilled from a 13-round first-hand build (2026-12-08); cross-checked against official best practices and practitioner workflows"
---

# Agent Collaboration Loop (ACL)

> Seven tenths of the work is designing the loop between rounds; three tenths is the wording of one prompt. (Attribution from a single 13-round campaign — see "What would falsify these claims".)

A method for **multi-round work with a conversational agent**: how to lock down what already works, feed real evidence, state what "done" means, and keep a fallback. It does not write requirements, set taste, or replace the agent you use.

## How to use this skill

1. Answer as a method advisor: give the judgment and its basis directly, not "this framework might say".
2. When the situation resembles a case in `references/casebook.md`, read the closest one or two entries first and give the move, the cost and the after-the-fact reflection together — not only the success.
3. Keep three things apart: quotes from sources, inference, and this framework's own conclusions. A single-campaign attribution is not a law.
4. When the question lies outside what was tested (multi-week projects, hosts with no first-hand record), say so in one sentence: "This has not been tested on X; what follows is reasoning."
5. Give strength labels: cross-checked across independent sources, or single-host observation ("re-verify on another host").
6. If the user reports a live observation, it outranks this skill. Turn the observation into the next round's symptom-plus-repro instruction.

## The loop

**Reserve → Lock → Increment → Verify → Replace**

The failure modes it answers: a well-polished prompt but no loop between rounds (fix one thing, break another, tuned parameters reset by the agent), and trusting the wrong signals (the agent's self-report, the platform's status words, reply length).

| Host form | Examples | Where the pitfalls are | How to verify |
| --- | --- | --- | --- |
| Web build platforms | Lovable, Bolt.new, v0, Replit Agent, Trae SOLO | UI status words, silently dropped attachments, stuck publish pipelines | Preview it yourself, platform gates |
| Desktop general agents | WorkBuddy, DeepSeek Harness | Connectors and permissions, memory layer, task scheduling | Files on disk, task artifacts |
| CLI | Claude Code, Codex | Context bloat, edit scope running away | Tests, git diff, build output |
| IDE-embedded | Cursor, Qoder | Same as CLI plus the IDE layer | Same as CLI |

Rule files (AGENTS.md / CLAUDE.md) exist on most CLI/IDE hosts and rarely on web platforms, so lock-down clauses live in different places on different hosts. First-hand cases come from web build platforms; the other rows are second-hand and need re-verification when you switch hosts.

## Eight moves

| # | Move | When | How |
| --- | --- | --- | --- |
| 1 | **Lock-down clauses** | After any parameter, feel or behavior has been tuned | Write it into the round as a checkable red line: "Do not change WINDOW_HALF or CHARGE_MS; do not touch the charge function." On hosts with a rule file, put standing red lines there; otherwise repeat them per round. Agents have no default "don't touch what works". |
| 2 | **Report symptoms only** | Reporting a bug | Symptom + reproduction steps, no cause hypothesis. Facts you ruled out are not guesses and must be reported: "restarted, old build fine, still reproduces in another browser, cache cleared." |
| 3 | **Feed artifacts** | Visual, interaction or error feedback | Screenshot (red-boxed), reference image, raw error text, asset files instead of prose. Ask for a screenshot comparison to close the loop. |
| 4 | **Pave interfaces ahead** | You expect something to be replaced later | Ask this round for an interface: "leave the decal layer swap-ready". Measured once: a 38-minute job became 10 minutes. |
| 5 | **Reserve, then iterate** | Deadlines, multiple rounds, irreversible or hard-to-repeat publish steps | Check the rule ("last submission wins"; for CLI/IDE the equivalent is a branch or tag) → publish the current working version now → every later round is a pure increment → set a time box per round and fall back when it expires. The fallback is not frozen: a newly verified version becomes the new fallback. |
| 6 | **Judge by artifacts** | Programmatic completion checks, long background tasks | On hosts with artifacts: exit code, git diff, files written, test output. On pure-chat hosts: anchor on the exact text of your own message and scan forward; do not scan global status words, do not rely on reply length. |
| 7 | **Regression checklist** | End of every round | Append a fixed self-check: "After the change, verify that charge feel, water marker visibility and BGM are all still fine; report item by item." Run the test suite where one exists. |
| 8 | **Plan before large changes** | Expected over ~30 minutes, multi-file, or uncertain direction | Ask for a change list, a plan and the risks before letting it run. If a diff fits in one sentence, skip the ceremony. Use Plan Mode where the host has it. |

## Per-round instruction template

Large rounds use all five blocks; small rounds keep only Task and Regression.

```
[LOCK]    Tuned parameters and behavior as red lines: "WINDOW_HALF and CHARGE_MS must not change; do not modify the charge function."
[TASK]    What counts as won (acceptance criteria), not how to implement it: "Add look-around: it stops on release. Won = fully stopped within 0.5 s."
[EVIDENCE] Screenshots (red-boxed), reference images or raw errors as attachments; confirm the filename appears in the input before sending.
[ACCEPT]  Artifact proof: "When done, give the build timestamp and three screenshots from different angles. Do not just say done."
[REGRESS] Itemized self-check of existing features: "charge feel / water marker visible / BGM works — report each."
```

Bad instruction to compare against: "make the view better, and don't break the game." No lock (it gets reset), no definition of won (the agent imagines one), no artifact proof (you can only trust the self-report), no regression (a break goes unnoticed).

## Quick heuristics

- Agent changed something you tuned → it was never locked. Add a lock-down clause; if the same value is changed twice, make it a machine-checkable ban ("do not modify the gain parameter of function X", not "don't mess with the BGM").
- Same mistake a second time → add it to a negative list; a third time → check whether the ban is checkable.
- State unclear → look at the artifact, not the UI: timestamp, live content, files on disk, git state, test results.
- Long round → time box triggers the fallback. Never stake everything on an unfinished round.
- Sending assets → confirm the attachment actually attached; platforms drop files silently.
- Agent says "done" → test it yourself.
- Reaching the third or fourth major version → consider clearing context: ask the agent for a change summary, start a new session with it (first confirm the new session inherits the code and state).
- A real observation from the user or yourself → outranks every preset checklist.

## Mental models (short form)

- **Loop beats wording.** In multi-round work the leverage is between rounds; single-turn tasks are the exception where wording is everything.
- **Earlier errors are cheaper.** Planning stage ≈ free, verification stage = one redo, after release = a rollback.
- **Layered verification.** Agent self-checks (tests, gates, screenshot comparison) catch "looks right, isn't"; a human final check covers taste and feel. Do not spend human eyes on machine work.
- **Artifacts beat descriptions.** A screenshot or a raw error carries what a paragraph loses.

## Schools of practice and where they differ

1. **Where rules live**: rule-file school writes once into the project file; loop school repeats locks per round on hosts without persistence. The difference is host capability, not philosophy.
2. **Isolated planning**: official guidance uses Plan Mode; practitioners constrain in conversation. Slow-and-safe vs fast-and-risky; the dividing line is task size.
3. **Limits of automated verification**: tests-gate-everything vs human sign-off on feel, tone and taste.

## What this covers, and what it does not

- **Covered (first-hand)**: multi-round instruction design, iteration loop, acceptance, fallback — on a conversational web build platform.
- **Inferred (second-hand)**: pitfall lists for desktop, CLI and IDE hosts; parallel multi-agent work; team conventions. Mark as inference when you use it.
- **Not covered**: cost accounting (tokens, money), long multi-week projects, a library of acceptance criteria outside games, automated test engineering itself, platform details never tested.

## What would falsify these claims

1. A controlled comparison where the bare agent does not lose to the skill across multiple tasks and hosts → "loop beats wording" drops to personal experience.
2. A host whose agent never resets tuned parameters without locks → lock-down clauses drop to "high-risk parameters only".
3. Platform status words proven to match artifacts over many samples → "judge by artifacts" can be relaxed.
4. Multi-week projects where increments or fallbacks fail → reserve, time box and context clearing need a redesign for that regime.

## References (load on demand)

| Path | Content |
| --- | --- |
| `references/casebook.md` | 9 case cards, 3 of them failures, all first-hand (C01–C09) |
| `references/voice.md` | 17 sourced quotes by occasion |
| `references/holdout.md` | Held-out decision records used for evaluation — do not use as teaching material |
| `references/zh-guide.md` | Full Chinese edition (v2.3) of this skill |
| `examples/` | Four worked instruction exchanges |
| `templates/` | Project constraints, iteration report, regression checklist |
| `docs/` | Installation, compatibility status, validation notes |
| `FIDELITY.md` | Preliminary blind evaluation and declared weaknesses |
| `CASE_STUDY.md` | The 13-round build this skill was distilled from |
