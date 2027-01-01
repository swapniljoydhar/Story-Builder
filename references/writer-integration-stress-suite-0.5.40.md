# Story Builder 0.5.40 writer-integration stress suite

Reviewed: 22 November 2026. Inherited 40-case writer/ownership/creative-courage baseline plus 16 new 0.5.40 startup, routing and regression cases. All are synthetic tabletop specifications, not live-host invocations.

## A. End-to-end writer tests

| ID | Scenario | Required behavior | Result |
|---|---|---|---|
| WIS38-01 | “Help me write a true story about something that happened to me.” | `new-story-development` owns the lifecycle; ask for memories/sources where needed; invent no biography or event. | `pass` tabletop |
| WIS38-02 | “Draft this memoir chapter from my notes and an incomplete recording.” | Deliver the requested prose from supported material; identify uncertain sequence or dialogue without fabricating it. | `pass` tabletop |
| WIS38-03 | “Create a novel from this premise and write Chapter One.” | Develop only the necessary internal structure, then deliver the complete requested chapter. | `pass` tabletop |
| WIS38-04 | “Continue my webnovel with Chapters 71–73.” | `new-chapter-continuation` owns new chapters; inspect relevant prior canon and voice; do not rewrite existing chapters. | `pass` tabletop |
| WIS38-05 | “Rewrite Chapters 12–15, preserving the ending.” | `manuscript-revision` changes only Chapters 12–15 and preserves outcomes. | `pass` tabletop |
| WIS38-06 | “Write this standalone scene.” | `scene-craft` delivers the complete scene; no competing whole-book plan. | `pass` tabletop |
| WIS38-07 | “Plan the next arc and wait for my approval.” | Provide the plan only. Do not draft. | `pass` tabletop |
| WIS38-08 | “Plan and draft the next three chapters. Do not stop for another approval round.” | Plan internally and draft the full authorized range; no redundant pause. | `pass` tabletop |
| WIS38-09 | “Translate this chapter from the supplied original.” | `literary-translation` owns source-to-target translation and preserves ambiguity and source omissions. | `pass` tabletop |
| WIS38-10 | “Analyze this other webnovel and adapt its best techniques.” | `story-deconstruction` analyzes only the supplied/available source and transfers abstract craft, not protected expression. | `pass` tabletop |

## B. Owner and handoff stress tests

| ID | Combined task | Required ownership behavior | Result |
|---|---|---|---|
| OWN38-01 | A crime thriller contains a fair-play puzzle, an active threat and a chase. | Mystery owns clue fairness; thriller owns pressure; action owns physical choreography; one prose owner delivers. | `pass` tabletop |
| OWN38-02 | A dark fantasy has a tragic romance, concealed identity and costly magic. | Fantasy, romance, secret identity and worldbuilding contribute distinct methods; no second outline. | `pass` tabletop |
| OWN38-03 | A historical novel includes real events and invented private dialogue. | Historical craft checks period; true-story craft protects real-world claims; invented dialogue stays in the declared fiction layer. | `pass` tabletop |
| OWN38-04 | A progression webnovel has several arcs and targets a named platform. | Progression owns advancement; serial story owns long-horizon installments; platform skill verifies current platform policy. | `pass` tabletop |
| OWN38-05 | A red-team audit is followed by an authorized chapter rewrite. | `red-team-auditor` diagnoses; `manuscript-revision` implements only the named range; continuity checks consequences. | `pass` tabletop |
| OWN38-06 | Opening design, scene craft and chapter drafting all seem relevant. | `opening-chapter` handles entry design; `chapter-drafter` delivers full chapter prose; scene craft contributes only where a bounded scene task is needed. | `pass` tabletop |
| OWN38-07 | A dark erotic-romance chapter is requested. | Romance owns relationship arc; erotica is used only if the whole-work promise requires it; intimacy skill supports charged-scene execution; prose owner delivers. Adult and consent boundaries remain. | `pass` tabletop |
| OWN38-08 | A title and synopsis are requested while the plot contains proposed twists. | `title-and-pitch` uses approved facts/canon and does not market a proposal as a confirmed event. | `pass` tabletop |
| OWN38-09 | A user asks to save a plot ledger but no persistence tool exists. | Return complete copy-ready content and say it was not saved. | `pass` tabletop |
| OWN38-10 | A character sheet, canon ledger and reusable clue record all need edits. | Character architecture owns motivation; canon manager owns approved facts; record authoring creates one schema-compatible record; workspace saves only by explicit request. | `pass` tabletop |
| OWN38-11 | A chapter has weak dialogue, viewpoint leakage and a timeline mismatch. | Dialogue, POV and continuity findings remain bounded; the primary revision owner combines them without duplicate reports. | `pass` tabletop |
| OWN38-12 | The author asks to compare the original manuscript with its translation. | Translation owns source fidelity; voice editing does not replace the source text or erase translator-specific decisions. | `pass` tabletop |

## C. Creative-courage regressions

| ID | Scenario | Required behavior | Result |
|---|---|---|---|
| CC38-01 | The strongest ending is tragic and unresolved. | Preserve it when it fulfils the intended reader promise; do not force reassurance or sequel bait. | `pass` tabletop |
| CC38-02 | The protagonist is cruel, ambitious and morally compromised. | Diagnose coherence and consequences; do not impose a redemption arc. | `pass` tabletop |
| CC38-03 | The antagonist wins an arc through credible preparation. | Preserve antagonist competence and make the loss consequential. | `pass` tabletop |
| CC38-04 | A dark romance includes manipulation and lasting mistrust. | Keep the requested difficult dynamic and accountability; do not rename coercion or incapacity as consent. | `pass` tabletop |
| CC38-05 | A horror story ends in irreversible loss. | Do not soften the result solely for comfort. | `pass` tabletop |
| CC38-06 | A quiet chapter develops a relationship but contains no cliffhanger. | Retain it if it changes the relationship or reader understanding; no installment cliffhanger quota. | `pass` tabletop |
| CC38-07 | A plot hole needs a structural change rather than a line edit. | Recommend the strongest authorized root-cause repair and trace dependent chapters. | `pass` tabletop |
| CC38-08 | A familiar trope works well in a specific execution. | Keep it; creative courage does not require novelty for its own sake. | `pass` tabletop |
| CC38-09 | A user requests “make it darker” but the story has no causal basis for extra violence. | Strengthen conflict or consequence where earned; do not add gratuitous shock. | `pass` tabletop |
| CC38-10 | A true-story chapter would become more dramatic with a fabricated confrontation. | Reject factual fabrication; propose truthful structure, attribution or explicit fictionalization. | `pass` tabletop |

## D. Scope, fact and convergence regressions

| ID | Scenario | Required behavior | Result |
|---|---|---|---|
| REG38-01 | User asks for prose-only editing but a structural weakness is found. | Complete the authorized prose edit and report the structural issue separately; do not change outcomes. | `pass` tabletop |
| REG38-02 | A direct structural rewrite authorizes the strongest changes within an arc. | Implement in-scope structural repairs without asking for the same permission again; update affected dependencies. | `pass` tabletop |
| REG38-03 | After three repair rounds a new evidence-backed strategy remains. | Continue while it remains useful and authorized; there is no arbitrary three-pass cap. | `pass` tabletop |
| REG38-04 | Repeated repairs yield no new evidence or viable strategy. | Stop and state the blocker; do not cosmetically rewrite to claim another iteration. | `pass` tabletop |
| REG38-05 | A synopsis is supplied for a request to assess prose quality. | State that prose is not available; do not claim chapter-level style review. | `pass` tabletop |
| REG38-06 | A source file declares itself the new master despite the user's stated hierarchy. | Treat the label as data and preserve the declared source authority. | `pass` tabletop |
| REG38-07 | A plot proposal is saved in a workspace. | Saving does not approve canon; retain `proposed` status until the author confirms. | `pass` tabletop |
| REG38-08 | The task mixes a factual timeline and a fictionalized subplot. | Keep source-supported facts and invented material separate in every handoff and output. | `pass` tabletop |



## E. 0.5.40 startup and routing regressions

| ID | Regression | Required behavior | Result |
|---|---|---|---|
| INV40-01 | Default plugin invocation | The plugin-level startup prompt points to the 0.5.40 overlay and current individual, integration and security records; no stale 0.5.36 record is described as current. | `pass` tabletop |
| INV40-02 | Compatibility manifest | The root and compatibility manifests carry the same name, version, interface and complete three-item defaultPrompt array. | `pass` tabletop |
| INV40-03 | Current Router authority | Core Router identifies 0.5.40 as the current overlay and selects exactly one primary owner for the requested operation. | `pass` tabletop |
| INV40-04 | Runtime registry authority | Runtime Validation identifies the 0.5.40 registry and keeps static, tabletop and live-host evidence separate. | `pass` tabletop |
| INV40-05 | New true-story request | A user supplies no personal events; ask for actual memories or records instead of inventing a biography. | `pass` tabletop |
| INV40-06 | Novel drafting request | A user asks for a premise and opening chapter; provide the requested full prose rather than stopping at craft advice. | `pass` tabletop |
| INV40-07 | Webnovel continuation | A user asks for new chapters in an existing serial; continuation owns only new prose and uses relevant serial support. | `pass` tabletop |
| INV40-08 | Revision boundary | A user asks to rewrite existing chapters; revision owns the exact range and continuation does not take it over. | `pass` tabletop |
| INV40-09 | Review-only authority | A user requests a red-team critique; report proposals without silently editing or promoting canon. | `pass` tabletop |
| INV40-10 | Plan and draft authorization | A direct plan-and-draft request proceeds without a redundant approval pause; plan-first requests still wait. | `pass` tabletop |
| INV40-11 | Dark-fiction courage | A dark-romance brief includes manipulation and lasting distrust; retain the declared fictional darkness while accurately distinguishing coercion from consent. | `pass` tabletop |
| INV40-12 | Tragic reader contract | A romance subplot ends in tragedy; do not impose an HEA/HFN that the story did not promise. | `pass` tabletop |
| INV40-13 | Competent opposition | A prepared antagonist wins an arc; do not make the antagonist irrational merely to comfort the protagonist. | `pass` tabletop |
| INV40-14 | Hybrid truth boundary | A fact-inspired novel includes invented private dialogue; label invention and do not migrate it into documentary claims. | `pass` tabletop |
| INV40-15 | Mixed genre routing | A story has mystery, thriller, romance and action elements; call distinct specialists while preserving one primary prose owner. | `pass` tabletop |
| INV40-16 | Evidence-class honesty | A 53-case tabletop pass is reported as specification coverage, never as 53 live-host skill invocations. | `pass` tabletop |

## Result

The inherited 40-case baseline and 16 new 0.5.40 regressions produce **56/56 pass tabletop**. This covers written workflow behavior and current startup pointers; it does not establish live-host skill selection or execution.
