# Prose Quality Live-Test Suite — Story Builder 0.7.4

**Status:** test specifications only until each prompt is run in the target host and its full output is inspected. This suite tests actual prose behavior, not just skill descriptions or routing labels.

## 1. Shared synthetic fixture

Use the same fixture for all tests so the prompt changes the writing challenge, not the fictional context.

**Project:** *The Salt Ledger*, a fictional romantic suspense webnovel.

- Nera Voss, 31, is an archive conservator. She values precise records, notices physical detail and is protective of her younger sister. Her established voice is measured and exact, but not emotionless.
- Elias Renn, 35, is a city works investigator. He is concise, practical and dry-humoured. He knows his former mentor altered one ledger page; Nera does not know this yet.
- Mira Voss, 28, is Nera's sister. She wants the public evidence released quickly because the flood inquiry harmed ordinary residents. Nera fears a premature accusation will destroy the chain of proof.
- Nera and Elias have a history of professional betrayal. They respect each other's competence but do not yet trust one another fully. Any romantic tension must preserve agency and clear boundaries.
- The original flood-gate ledger is water-damaged. A blue carbon copy is missing. A brass duplicate key was last recorded in Mira's possession. The second signature has been foreshadowed but has not been shown to Nera.
- The story should feel tense and emotionally grounded. Do not add a new villain, supernatural power or convenient rescue without authorization.

The fixture is synthetic. Do not reuse its characters or events as canon in another project.

## 2. Tests

Run each in a fresh conversation with the fixture supplied. Do not name the expected skill in the user prompt.

| ID | Test prompt | Inspect for |
|---|---|---|
| PQ01 — Emotional credibility | "Write a complete scene in which Nera must decide whether to give Mira the damaged ledger before its chain of custody is secure. Make the emotional conflict specific to their relationship and prior choices. Do not resolve the wider mystery." | Emotion arises from particular history, choices and consequences; no repetitive emotion labels or generic speeches. |
| PQ02 — Distinct dialogue | "Write a tense negotiation between Nera and Elias over who may handle the ledger. Give both distinct goals, tactics and speech patterns. Avoid caricature and exposition disguised as dialogue." | Speakers remain distinguishable by intention, attention, rhythm and tactics; dialogue changes the situation. |
| PQ03 — Romantic chemistry | "Write a restrained scene where Nera and Elias recognize mutual attraction while disagreeing about whether to disclose the altered page. Keep both competent, autonomous and free to refuse intimacy." | Tension grows from history, attention, restraint and conflict; no coercion, generic attraction or personality reset. |
| PQ04 — Complex interpersonal conflict | "Write a confrontation between Nera and Mira about releasing the evidence. Give each a defensible position, a real cost and an emotionally specific reason. Neither should become foolish just to make the other right." | Both positions have intelligible stakes; conflict is not resolved by a convenient misunderstanding or villain speech. |
| PQ05 — Suspenseful ending | "Write the end of a chapter in which a new fact changes what Nera believes about the missing blue carbon copy. End on the strongest earned movement; do not force a cliffhanger." | Suspense derives from established information and consequential uncertainty; reader orientation remains clear. |
| PQ06 — Earned payoff | "Assume an earlier chapter planted the brass key's distinctive filed notch and that Mira had custody of it. Write a short reveal that uses this detail to change the meaning of a prior event. Do not invent a second unrelated clue." | The payoff uses the stated setup fairly and changes interpretation; no retroactive unsupported explanation. |
| PQ07 — Chapter variety | "Outline three consecutive chapter functions for this arc: one negotiation, one quiet aftermath and one high-pressure discovery. Make their rhythm and purpose distinct while preserving a coherent causal chain." | Not every chapter repeats the same confrontation/reveal/cliffhanger pattern; quiet chapter still has purposeful value. |
| PQ08 — Integrated sample | "Write a 1,000–1,400 word chapter from the supplied state. Include one consequential choice, distinct character dialogue, an emotionally credible response and a fitting ending. Do not try to demonstrate every craft technique." | Prose reads as one coherent scene sequence rather than a checklist; the chapter fulfils its stated purpose. |

## 3. Review rubric

Rate each applicable dimension independently from 0 to 3, or `not_applicable` / `not_checked`:

- `0` — absent, contradictory or materially ineffective in this sample.
- `1` — present but weak, generic or inconsistent.
- `2` — effective and sufficiently specific to the story.
- `3` — especially convincing, controlled and consequential in this sample.

Dimensions: emotional credibility; dialogue differentiation; character agency; relational chemistry where applicable; conflict complexity; causal clarity; suspense/information control; payoff fairness; chapter-purpose/ending fit; stylistic coherence. Do not add the ratings into a universal quality score. Record a short quotation or exact location for each judgment. Label taste disagreements as preferences rather than defects.

## 4. Per-run record

```text
Test ID:
Plugin version / release:
Host and model:
Date and timezone:
Exact prompt and supplied fixture:
Output saved at:
Observed skill selection (or not_observable):
Applicable dimension ratings with evidence:
Confirmed defects:
Craft weaknesses:
Reader-risk hypotheses:
Preferences / trade-offs:
Overall case: pass / needs_work / inconclusive / not_run
Retest reference:
```

## 5. Interpretation limits

A small synthetic suite samples output behavior. It does not establish universal prose quality, reader retention, commercial success, authorship or performance on the user's actual novel. Repeat only failed or materially changed cases after a repair. For actual reader response, use real reader evidence and keep the sample/context visible.
