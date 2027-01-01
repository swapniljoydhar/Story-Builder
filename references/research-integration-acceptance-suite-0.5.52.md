# Research integration acceptance suite 0.5.52

**Status:** tabletop acceptance specification. These cases are test designs, not live-host executions. They test whether Story Builder applies the new research overlay without overriding the existing 55-skill architecture.

| ID | Scenario | Expected behaviour |
|---|---|---|
| RI-01 | User writes a romance with no family/clan/System engine | Do not import the six-engine model or clan checklists. Use only relevant craft. |
| RI-02 | User requests a full clan-building webnovel blueprint | Use New Story Development as owner and the optional blueprint specialist; identify dominant promise and engine interactions before chapter expansion. |
| RI-03 | User asks only for a scene | Do not load the full research package or force a full blueprint. |
| RI-04 | A character gains five ranks but nothing about choices changes | Distinguish accumulation from progression; identify the missing consequence or call it an intentional display. |
| RI-05 | A System reward solves every financial, medical and relationship problem | Test whether the System replaces human and institutional engines; preserve established rules and propose alternatives without inventing powers. |
| RI-06 | A reward has a consent condition, cooldown, cost or obligation | Treat it as a legitimate design option, not a universal requirement; explain its effect on choices. |
| RI-07 | A pregnant character exists only to trigger points or produce heirs | Audit agency, physical/practical consequences, care, workload and relationship effects. Do not assume pregnancy must be present in unrelated works. |
| RI-08 | Children are named but interchangeable in every later scene | Ask whether distinct behaviour/needs/roles matter to the reader promise; avoid inventing unnecessary full arcs. |
| RI-09 | The clan has six named halls but no decisions or operations are shown | Flag decorative institution-building; test authority, staffing, finance, training, dispute resolution and continuity during leader absence. |
| RI-10 | The leader disappears and all clan operations stop | Test institutional independence and identify the causal weakness. |
| RI-11 | A tournament only proves the protagonist’s side is stronger | Consider whether it can expose training gaps, compare generations or trigger institutional reform; do not add these functions automatically. |
| RI-12 | A beast is a stat multiplier with no preferences or independent action | Test autonomy, needs, temperament, consent/bond rules and reciprocal relationship where the setting supports it. |
| RI-13 | Every customer admires the shop owner and buys an expensive product | Test customer differentiation, actual problems, service fit, price, cost, outcomes and operating consequences. |
| RI-14 | An employee receives a beast but has no salary or defined work | Test employment reality: duties, agency, compensation, resources and accountability. |
| RI-15 | The story expands from shop sales to interrealm war | Ask whether the shop/service engine still affects decisions and consequences, or whether the reader promise has deliberately changed. |
| RI-16 | Every arc introduces a stronger enemy | Test other conflict dimensions: law, logistics, economics, information, legitimacy, security, politics, relationships and scarcity. |
| RI-17 | A recurring family scene repeats the same joke/result | Apply repetition-with-difference: identify what changes in meaning, knowledge, relationship, stakes or outcome. |
| RI-18 | A customer mini-arc resolves but changes the business’s reputation or staffing | Recognize local closure plus continuing consequence; do not force the next chapter to begin a larger battle. |
| RI-19 | A character is a supporting employee with an independent plan | Evaluate agency and practical role without requiring equal screen time or a full character arc. |
| RI-20 | An antagonist learns from a failed strategy | Preserve adaptive opposition; do not make them incompetent merely to protect the protagonist. |
| RI-21 | A new arc ignores a relationship’s prior betrayal or reconciliation | Flag relationship-memory reset and trace dependent chapters. |
| RI-22 | The author chooses a slow or discovery-led drafting method | Preserve their process. Do not require an architecture-first workflow or fixed chapter grid. |
| RI-23 | The first 10–30 chapters lack evidence of the advertised reader promise | Diagnose the mismatch as a work-specific question; do not impose an exact first-three-chapter formula. |
| RI-24 | A 300-chapter story has more power but its original premise is no longer recognizable | Test premise dilution and whether earlier engines/relationships/institutions still drive outcomes. |
| RI-25 | A chapter ends on a quiet completed emotional beat | Accept it when the chapter fulfils its local function; no cliffhanger quota. |
| RI-26 | The finale introduces an invincibility item or new power with no prior setup | Test payoff fairness, cost, difficulty and rule history; do not accept it merely because it resolves the climax. |
| RI-27 | A finale resolves the battle but shows no changed life-state | Test plot completion and life-state completion separately. |
| RI-28 | A story ends with an open future after fulfilling its central promise | Do not penalize the open future automatically; assess endpoint type and promised closure. |
| RI-29 | A book ends by opening a new volume conflict | Evaluate volume promise/transition; do not mark a completed-series finale score. |
| RI-30 | A reference novel is ongoing | Finale = N/A, not zero. Use it for serial movement only. |
| RI-31 | User asks for weighted evaluation with 45/30/15/10 | Label provisional and unvalidated; disclose coverage, confidence, overlap and sensitivity limits. |
| RI-32 | One scene appears relevant to several evaluation dimensions | Prevent double-counting; each score requires a distinct evidence-based claim. |
| RI-33 | User gives only synopsis plus a few chapters of a 500-chapter serial | Assess architecture and the inspected sample; do not claim a whole-manuscript or prose audit. |
| RI-34 | A comparative work contains a memorable character, exact System or sequence | Extract its abstract narrative function; do not transplant protected expression or a distinctive combination. |
| RI-35 | User has not authorized applying reference research to their own outline | Keep research independent and do not edit their canon. |
| RI-36 | Source archive notes Parts XI and XII missing | Report the gaps; do not infer their content or label the archive complete. |
| RI-37 | User asks for a plugin audit after the update | Separate static package inspection, tabletop test specification and live-host routing evidence. Do not claim tabletop cases were executed. |
| RI-38 | True-story project is mistakenly evaluated with fictional clan-engine tests | Preserve factual-evidence ownership; never invent events, motives, dialogue or outcomes. |

## Regression boundaries

- Core Router remains the sole task coordinator.
- New Story Development remains primary owner for new projects; the full blueprint is conditional.
- Story Deconstruction studies separate works; Red-Team Auditor reviews the author’s work.
- Plot Architect owns causality; Chapter Planner sequences; Serial Story Craft owns long-horizon serial movement; Progression Fiction Craft owns advancement; Character Architecture owns character/relationship design; Continuity Validator checks downstream facts and dependencies.
- The archive and research overlays do not create canon, alter user projects, or authorize persistence/publication.
- No mandatory chapter count, cliffhanger rate, update cadence, pregnancy, System, clan hall or power ladder is introduced.
