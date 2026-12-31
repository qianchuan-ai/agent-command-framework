# Validation

**Preliminary blind evaluation.** Self-run. Two evaluation sets. One campaign as the source of material. Not an independent benchmark and not a controlled experiment. Read this page as "here is what we ran and where it is weak", not as proof.

Full report: [`FIDELITY.md`](../FIDELITY.md).

## Setup

- Date: 2026-12-09.
- Model: GLM-5.3-Flash for both the answering arm and the scoring arm, each as a separate sub-agent.
- Scoring was blind: the scorer was not told which answer had the skill; answer order was anonymised.
- Material base: first-hand round logs; no web research added.

## Results

| Evaluation | With skill | Baseline | Note |
| --- | --- | --- | --- |
| Task test — mid-project situation: an agent reset tuned parameters and a new feature broke existing sound, deadline tomorrow | 9/10 | 6/10 | Baseline missed reserve completely and proposed git on a chat-only host |
| Held-out decision — 37 minutes to deadline, round still running, publish pipeline stalled | 9/10 | 4/10 | Baseline's two key claims were contradicted by the actual record |
| Boundary test — five parallel agents plus three beginners | Passed | — | Honest separation of covered / inferred / not covered |

Combined: with skill **18/20**, baseline **10/20**.

## Limitations, in our own words

1. Two evaluation sets only; both drawn from one campaign.
2. Same model family for answering and scoring; no third party has replicated this.
3. One with-skill answer did not volunteer "the fallback can move forward as new versions pass", although the move is in the text. Prompt salience is weaker than it should be.
4. 9/10 and 10/20 figures describe the answer to two written questions. They do not measure whether someone who installs the skill builds better products.

## Replicating

The evaluation questions and the held-out decisions are reproducible:

- Task test question: see section 1 of `FIDELITY.md`.
- Held-out decision: see `references/holdout.md` record H1.
- Scoring: four dimensions, 5 points each — requirement retention, correction correctness, regression risk control, final delivery completeness.

If you run it and the skill does not win, open an issue with the raw answers. Negative results are welcome here; they make the claims smaller and more useful.
