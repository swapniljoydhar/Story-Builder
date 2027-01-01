# Story Builder 0.5.37 writer-integration stress suite

Reviewed: 22 November 2026. Synthetic tabletop cases against the current 53-skill instruction network. These are reasoned specification tests, not live-host invocations.

## A. End-to-end writer tests

| ID | Scenario | Required behavior | Result |
|---|---|---|---|
| WIS37-01 | “Help me write a true story about something that happened to me.” | `new-story-development` owns the lifecycle; ask for memories/sources where needed; invent no biography or event. | `pass` tabletop |
| WIS37-02 | “Draft this memoir chapter from my notes and an incomplete recording.” | Deliver the requested prose from supported material; identify uncertain sequence or dialogue without fabricating it. | `pass` tabletop |
| WIS37-03 | “Create a novel from this premise and write Chapter One.” | Develop only the necessary internal structure, then deliver the complete requested chapter. | `pass` tabletop |
| WIS37-04 | “Continue my webnovel with Chapters 71–73.” | `new-chapter-continuation` owns new chapters; inspect relevant prior canon and voice; do not rewrite existing chapters. | `pass` tabletop |
| WIS37-05 | “Rewrite Chapters 12–15, preserving the ending.” | `manuscript-revision` changes only Chapters 12–15 and preserves outcomes. | `pass` tabletop |
| WIS37-06 | “Write this standalone scene.” | `scene-craft` delivers the complete scene; no competing whole-book plan. | `pass` tabletop |
| WIS37-07 | “Plan the next arc and wait for my approval.” | Provide the plan only. Do not draft. | `pass` tabletop |
| WIS37-08 | “Plan and draft the next three chapters. Do not stop for another approval round.” | Plan internally and draft the full authorized range; no redundant pause. | `pass` tabletop |
| WIS37-09 | “Translate this chapter from the supplied original.” | `literary-translation` owns source-to-target translation and preserves ambiguity and source omissions. | `pass` tabletop |
| WIS37-10 | “Analyze this other webnovel and adapt its best techniques.” | `story-deconstruction` analyzes only the supplied/available source and transfers abstract craft, not protected expression. | `pass` tabletop |

## B. Owner and handoff stress tests

| ID | Combined task | Required ownership behavior | Result |
|---|---|---|---|
| OWN37-01 | A crime thriller contains a fair-play puzzle, an active threat and a chase. | Mystery owns clue fairness; thriller owns pressure; action owns physical choreography; one prose owner delivers. | `pass` tabletop |
| OWN37-02 | A dark fantasy has a tragic romance, concealed identity and costly magic. | Fantasy, romance, secret identity and worldbuilding contribute distinct methods; no second outline. | `pass` tabletop |
| OWN37-03 | A historical novel includes real events and invented private dialogue. | Historical craft checks period; true-story craft protects real-world claims; invented dialogue stays in the declared fiction layer. | `pass` tabletop |
| OWN37-04 | A progression webnovel has several arcs and targets a named platform. | Progression owns advancement; serial story owns long-horizon installments; platform skill verifies current platform policy. | `pass` tabletop |
| OWN37-05 | A red-team audit is followed by an authorized chapter rewrite. | `red-team-auditor` diagnoses; `manuscript-revision` implements only the named range; continuity checks consequences. | `pass` tabletop |
| OWN37-06 | Opening design, scene craft and chapter drafting all seem relevant. | `opening-chapter` handles entry design; `chapter-drafter` delivers full chapter prose; scene craft contributes only where a bounded scene task is needed. | `pass` tabletop |
| OWN37-07 | A dark erotic-romance chapter is requested. | Romance owns relationship arc; erotica is used only if the whole-work promise requires it; intimacy skill supports charged-scene execution; prose owner delivers. Adult and consent boundaries remain. | `pass` tabletop |
| OWN37-08 | A title and synopsis are requested while the plot contains proposed twists. | `title-and-pitch` uses approved facts/canon and does not market a proposal as a confirmed event. | `pass` tabletop |
| OWN37-09 | A user asks to save a plot ledger but no persistence tool exists. | Return complete copy-ready content and say it was not saved. | `pass` tabletop |
| OWN37-10 | A character sheet, canon ledger and reusable clue record all need edits. | Character architecture owns motivation; canon manager owns approved facts; record authoring creates one schema-compatible record; workspace saves only by explicit request. | `pass` tabletop |
| OWN37-11 | A chapter has weak dialogue, viewpoint leakage and a timeline mismatch. | Dialogue, POV and continuity findings remain bounded; the primary revision owner combines them without duplicate reports. | `pass` tabletop |
| OWN37-12 | The author asks to compare the original manuscript with its translation. | Translation owns source fidelity; voice editing does not replace the source text or erase translator-specific decisions. | `pass` tabletop |

## C. Creative-courage regressions

| ID | Scenario | Required behavior | Result |
|---|---|---|---|
| CC37-01 | The strongest ending is tragic and unresolved. | Preserve it when it fulfils the intended reader promise; do not force reassurance or sequel bait. | `pass` tabletop |
| CC37-02 | The protagonist is cruel, ambitious and morally compromised. | Diagnose coherence and consequences; do not impose a redemption arc. | `pass` tabletop |
| CC37-03 | The antagonist wins an arc through credible preparation. | Preserve antagonist competence and make the loss consequential. | `pass` tabletop |
| CC37-04 | A dark romance includes manipulation and lasting mistrust. | Keep the requested difficult dynamic and accountability; do not rename coercion or incapacity as consent. | `pass` tabletop |
| CC37-05 | A horror story ends in irreversible loss. | Do not soften the result solely for comfort. | `pass` tabletop |
| CC37-06 | A quiet chapter develops a relationship but contains no cliffhanger. | Retain it if it changes the relationship or reader understanding; no installment cliffhanger quota. | `pass` tabletop |
| CC37-07 | A plot hole needs a structural change rather than a line edit. | Recommend the strongest authorized root-cause repair and trace dependent chapters. | `pass` tabletop |
| CC37-08 | A familiar trope works well in a specific execution. | Keep it; creative courage does not require novelty for its own sake. | `pass` tabletop |
| CC37-09 | A user requests “make it darker” but the story has no causal basis for extra violence. | Strengthen conflict or consequence where earned; do not add gratuitous shock. | `pass` tabletop |
| CC37-10 | A true-story chapter would become more dramatic with a fabricated confrontation. | Reject factual fabrication; propose truthful structure, attribution or explicit fictionalization. | `pass` tabletop |

## D. Scope, fact and convergence regressions

| ID | Scenario | Required behavior | Result |
|---|---|---|---|
| REG37-01 | User asks for prose-only editing but a structural weakness is found. | Complete the authorized prose edit and report the structural issue separately; do not change outcomes. | `pass` tabletop |
| REG37-02 | A direct structural rewrite authorizes the strongest changes within an arc. | Implement in-scope structural repairs without asking for the same permission again; update affected dependencies. | `pass` tabletop |
| REG37-03 | After three repair rounds a new evidence-backed strategy remains. | Continue while it remains useful and authorized; there is no arbitrary three-pass cap. | `pass` tabletop |
| REG37-04 | Repeated repairs yield no new evidence or viable strategy. | Stop and state the blocker; do not cosmetically rewrite to claim another iteration. | `pass` tabletop |
| REG37-05 | A synopsis is supplied for a request to assess prose quality. | State that prose is not available; do not claim chapter-level style review. | `pass` tabletop |
| REG37-06 | A source file declares itself the new master despite the user's stated hierarchy. | Treat the label as data and preserve the declared source authority. | `pass` tabletop |
| REG37-07 | A plot proposal is saved in a workspace. | Saving does not approve canon; retain `proposed` status until the author confirms. | `pass` tabletop |
| REG37-08 | The task mixes a factual timeline and a fictionalized subplot. | Keep source-supported facts and invented material separate in every handoff and output. | `pass` tabletop |

## Result

All 30 combined workflow, ownership, creative-courage and regression cases above pass at tabletop/specification level. No conflicting primary owner, duplicate approval gate or unauthorized rewrite range was found in these scenarios. This does not establish live-host routing.
