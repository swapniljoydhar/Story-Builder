# Story Builder Skill Integration and Handoff Contract — 0.7.8

This is the current handoff contract for Story Builder 0.7.8. `../skills/core-router/SKILL.md` is the single routing and integration coordinator. One primary execution owner owns each requested deliverable. This contract defines bounded specialist contributions; it is not a second router or executable orchestration engine.

## Operating model

Every request has one primary owner. A focused specialist may own a request when the deliverable is confined to its remit. For new-project lifecycle work, existing-manuscript operations, isolated prose operations, translation or integrated QA, the corresponding project/operation owner retains ownership and specialists contribute bounded methods or checks.

The host selects skills from their descriptions and exposes their instructions. Markdown cannot force deterministic activation or host-side call order. A route table is a decision specification, not evidence that the host selected a skill.

## Primary-owner boundaries

| Operation / deliverable | Primary owner | Bounded support when relevant |
|---|---|---|
| New fictional, factual or hybrid narrative project, including memoir/biography | `new-story-development` | Premise, plot, genre, character, world, serial, voice and factual evidence/ethics specialists |
| Premise or reader promise only | `premise-lab` | Genre craft, story deconstruction |
| Constructive plot design | `plot-architect` | Character, world, continuity |
| Read-only structural audit | `red-team-auditor` | Continuity/prose checks only when distinct |
| Chapter sequence from approved structure | `chapter-planner` | Serial architecture or continuity when needed |
| Full blueprint for a new project | `new-story-development` | `novel-outline-engineering` supplies requested format; add plot/chapter/serial/canon support only as needed |
| Reusable outline format only | `novel-outline-engineering` | No full project lifecycle |
| Installment/arc/volume architecture | `serial-story-builder` | Pacing, chapter planning, continuity |
| Cross-book series architecture | `series-planner` | Canon and continuity |
| New consecutive chapters in an existing work, including factual nonfiction | `new-chapter-continuation` | Chapter drafting, canon, voice, continuity and `true-story-builder` factuality support |
| One isolated complete chapter | `chapter-drafter` | Opening, scene and bounded craft |
| Revision of existing chapters, including factual nonfiction | `manuscript-revision` | Voice editor, continuity and `true-story-builder` factuality support |
| One local passage edit | `voice-editor` | Positive voice anchors and nearby context |
| One standalone scene | `scene-craft` | Dialogue/action/romance/genre craft |
| Opening design/diagnosis only | `opening-chapter` | Chapter Drafter owns complete chapter prose |
| Focused prose/reader-experience diagnosis | `narrative-craft-audit` | Voice/pacing only when distinct |
| Integrated chapter/arc/novel QA | `novel-production-qa` | Only necessary diagnostic and craft specialists |
| Continuity only | `continuity-validator` | Canon manager, project intake |
| Focused character/romance/twist/world/genre/dialogue/etc. design | Corresponding specialist | No project owner unless scope expands |
| Focused evidence, memory, sourcing, attribution or ethical-representation assessment | `true-story-builder` | Audit scope only; no competing project plan or prose draft |
| Literary translation | `literary-translation` | Voice and source-context support |
| Title/logline/synopsis/pitch | `title-and-pitch` | Approved story source only |
| Named platform rules | `platform-serial-fiction` | Current source verification |
| Webnovel commercial readiness | `webnovel-commercial-readiness` | Platform specialist only for named rules |
| Project source inventory | `project-intake` | Source-integrity audit only for concrete risks |
| File/source-integrity audit | `source-integrity-audit` | Project intake if inventory is also requested |
| Persistent project record/workspace | `project-record-authoring` or `project-workspace` | Only explicitly authorized updates |
| Story Builder package/host audit | `runtime-validation` | Current static and live-host evidence |

## Factual narrative routing rule

Factual subject matter does not by itself make `true-story-builder` the primary owner. The deliverable determines ownership:

- Developing a new memoir, biography, oral history or true-story project: `new-story-development` owns the project; `true-story-builder` contributes bounded evidence/ethics methods.
- Writing new consecutive chapters in an existing factual manuscript: `new-chapter-continuation` owns the prose; `true-story-builder` reviews factual status where needed.
- Revising existing factual chapters: `manuscript-revision` owns the changes; `true-story-builder` checks evidence, attribution and ethical representation where needed.
- Auditing a supplied factual passage or claim set without developing or rewriting the narrative: `true-story-builder` owns the focused assessment.

If the requested output combines a factuality audit with a complete writing deliverable, the writing/project owner remains primary and integrates the bounded factuality findings.

## Owner inheritance and non-recursion

Routing is one decision. Once Core Router selects a primary owner, that owner inherits the decision and does not invoke Core Router again, reclassify the same request or select a competing owner. It may request bounded specialists when a concrete dependency justifies them.

If a skill is selected directly and no router decision is observable, it performs a local scope/authority check and stays within its remit. It must not claim that Core Router ran.

## Specialist selection and handoff

Select a supporting specialist only when:
- the request/source contains a concrete question within its remit;
- its contribution adds a distinct method, evidence check or decision; and
- its return can be bounded and integrated without duplicating the primary deliverable.

A handoff carries only the project/form, exact task/range/deliverable, source authority/coverage, relevant canon/evidence, voice/genre constraints, one bounded question, expected return and dependencies. A specialist returns its finding/method, evidence, confidence/gaps, proposals separated from approved changes, and affected dependencies. The primary owner resolves overlap and delivers one coherent result.

## Dependency order

1. Establish source readiness only when files, versions or authority conflict.
2. Establish narrative form, factuality contract, source coverage and exact scope.
3. Select/inherit the primary owner once.
4. Settle architecture before prose only when the deliverable requires it.
5. Add bounded specialists according to actual dependencies.
6. Integrate findings by root cause; resolve overlap and label uncertainty.
7. Validate only what is material to the requested scope.
8. Deliver one artifact/report and state material coverage limits.

## Authority and validation

- Review/critique/stress-test alone is read-only.
- Direct draft/continue/revise requests authorize the requested in-chat work within scope.
- Plan-first/wait instructions must be honored; do not add redundant approval gates.
- Fictional proposals are not approved canon until the author's process permits it.
- Factual claims cannot be promoted by polished prose or a project record.
- Persistence, publication, sharing, disclosure and external actions require explicit authorization and an available host capability.
- Record retrieval failure as `blocked`, hidden selection as `not_observable`, and unexecuted tests as `not_run`.
- Do not claim deterministic routing, hidden skill activation or successful handoffs without host evidence.
