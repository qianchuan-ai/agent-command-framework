# Contributing

Five kinds of contribution are useful here, in order.

## 1. Reports from your own agent runs

The most valuable thing you can send is a first-hand record: what you asked, what came back, what broke, what fixed it. Use the issue templates — bug report, compatibility report, or a case for the casebook.

A case needs: date, host and model, the situation, what you sent, what the agent did, what the artifact showed, the lesson. If it failed and the fix was not clean, send it anyway. Three of the nine case cards are failures on purpose.

## 2. Skill edits

- Keep `SKILL.md` in English and under about 250 lines. The full Chinese methodology lives in `references/zh-guide.md` and is not a place to add new rules.
- New rules go in the eight-move table only if you can point to an incident that justifies them. Add the case to `references/casebook.md` first, then the move.
- Never strengthen wording (for example from "preliminary" to "benchmark"). If anything, weaken it.
- Keep the "what would falsify these claims" section current. A new claim needs a way to be proven wrong.

## 3. Translations

`references/zh-guide.md` is at v2.3; the English `SKILL.md` is at 3.0 and no longer mirrors it sentence by sentence. A Chinese translation of 3.0, or any other language, is welcome as a new file under `references/`, linked from `SKILL.md`.

## 4. Host notes

Tested the skill on a host not listed in `docs/compatibility.md`? Add a row with the level (tested / format-compatible / planned), the host version, the model, what broke, and the date. Do not move a level up without a multi-round run to justify it.

## 5. Fixes to examples and templates

Small wording fixes are welcome as pull requests. Do not add an example that is not drawn from a real exchange.

## The line we do not cross

- No invented conversations, no invented quotes, no made-up numbers.
- No generated reviews, stars or engagement.
- Do not add "significant", "state of the art" or similar to describe our own evaluation.

## Process

Fork, branch, change, open a pull request. One topic per pull request. If a change is more than a paragraph of prose, open an issue first so the discussion happens before the work.
