# Story Builder Skill Integration and Handoff Contract — 0.7.7

This is the current handoff contract for Story Builder 0.7.7. `../skills/core-router/SKILL.md` remains the single routing and integration coordinator. The primary execution owner owns the requested artifact. This contract defines bounded specialist contributions; it is not a second router or an executable orchestration engine.

## Operating model

Every request has one primary owner. A focused specialist can be that owner when the deliverable is confined to its remit. For a new-project lifecycle, existing-manuscript operation, isolated prose operation or integrated QA request, the corresponding project/operation owner retains ownership and specialists contribute only bounded methods or checks.

The host selects skills from their descriptions and exposes their instructions. Markdown files cannot force deterministic activation or host-side call order. A route table is a decision specification, not proof of selection.

## Responsibility split

| Layer | Owns | Does not own |
|---|---|---|
| Core Router | Form/operation/scope classification, one primary-owner decision, high-level route and integration | Specialist method or guaranteed host selection |
| Primary execution owner | Requested artifact and integration of specialist returns | Expanding scope or overruling author authority |
| Specialist | One distinct method, bounded finding or validation | Competing end-to-end plan, duplicate report or unauthorized changes |
| `novel-production-qa` | Integrated quality assessment across five dimensions and chapter/arc/novel scopes | Automatic rewrite or universal literary score |
| Test/audit references | Specifications and version-specific evidence | Proof of current host behavior until executed |

## Owner inheritance and non-recursion

Routing is a single decision. Once Core Router selects a primary owner:

1. The owner inherits that selection and proceeds with its own task-specific workflow.
2. It does not invoke Core Router again, reclassify the same request or select a competing owner.
3. It may request bounded specialists where a concrete dependency justifies them.
4. A specialist does not become primary merely because its topic appears in the prompt.
5. If a skill is selected directly and no router decision is observable, it performs a local scope/authority check and stays in its remit. It must not claim Core Router ran.

## Primary-owner boundaries

| Operation/deliverable | Primary owner | Permitted support when useful |
|---|---|---|
| New narrative project lifecycle | `new-story-development` | Premise, plot, genre, character, worldbuilding, chapter/serial, voice and factual support |
| Premise only | `premise-lab` | Genre craft, story deconstruction |
| Full blueprint for a new project | `new-story-development` | `novel-outline-engineering` format; plot/chapter/canon/serial support as needed |
| Reusable outline format only | `novel-outline-engineering` | No full project lifecycle |
| Constructive plot design | `plot-architect` | Character, world, continuity |
| Read-only structural audit | `red-team-auditor` | Continuity/prose checks only when distinct |
| Chapter order from approved structure | `chapter-planner` | Serial architecture or continuity when needed |
| Installment/arc/volume architecture | `serial-story-builder` | Pacing, chapter sequence, continuity |
| Cross-book architecture | `series-planner` | Canon and continuity |
| New consecutive chapters in an existing work | `new-chapter-continuation` | Chapter drafting, canon, voice, continuity and factual review |
| One isolated complete chapter | `chapter-drafter` | Opening, scene, dialogue or genre craft |
| Revision of existing chapters | `manuscript-revision` | Voice editor, continuity and relevant craft |
| One local passage edit | `voice-editor` | Positive voice anchors and surrounding context |
| One standalone scene | `scene-craft` | Dialogue/action/romance/genre craft |
| Opening design/diagnosis only | `opening-chapter` | Chapter Drafter owns complete chapter prose |
| Focused prose/reader-experience diagnosis | `narrative-craft-audit` | Voice/pacing when distinct |
| Integrated chapter/arc/novel QA | `novel-production-qa` | Only necessary diagnostics and specialists |
| Continuity only | `continuity-validator` | Canon manager, project intake |
| Focused character/romance/twist/world/genre/dialogue/etc. design | Corresponding specialist | No project owner unless scope expands |
| Factual narrative/evidence/ethics | `true-story-builder` | Bounded help to project owner for hybrid work |
| Literary translation | `literary-translation` | Voice and source-context support |
| Title/logline/synopsis/pitch | `title-and-pitch` | Approved story source only |
| Named platform rules | `platform-serial-fiction` | Current source verification |
| Webnovel commercial readiness | `webnovel-commercial-readiness` | Platform specialist only for named rules |
| Project source inventory | `project-intake` | Source-integrity audit only for concrete risks |
| File/source-integrity audit | `source-integrity-audit` | Project intake if inventory is also requested |
| Persistent project record/workspace | `project-record-authoring` or `project-workspace` | Only explicitly authorized updates |
| Story Builder package/host audit | `runtime-validation` | Current static and live-host evidence |

## Specialist selection

Select a supporting specialist only when:
- the request/source contains a concrete question inside its remit;
- the contribution adds a distinct method, evidence check or decision; and
- its return can be bounded and integrated without duplicating the primary deliverable.

A specialist handoff should carry only: project identity/form, exact task/range/deliverable, source authority/coverage, relevant canon/evidence, voice/genre constraints, one bounded question, expected return and dependencies. The specialist returns its finding/method, evidence, confidence/gaps, proposals separated from approved changes, and affected dependencies. The primary owner resolves overlap and produces one coherent result.

## Dependency order

1. Establish source readiness only when files, versions or authority conflict.
2. Establish form, factuality contract, source coverage and exact scope.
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
