# Story Builder Skill Integration and Handoff Contract — 0.7.4

**Current for Story Builder 0.7.4.** The package contains 56 host-selected Markdown instruction skills. `../skills/core-router/SKILL.md` is the sole routing and integration coordinator. One execution owner performs the requested operation and owns the final artifact. This contract governs bounded specialist handoffs; it does not create a second router or executable orchestration layer.

## 1. Operating model

Every request has one primary end-to-end owner, or one focused owner for a genuinely standalone task. Supporting skills contribute only a distinct method, finding or validation. They do not create competing plans, duplicate reports, alternative drafts or unnecessary approval gates.

The host selects skills from their descriptions and makes their instructions available. Markdown instructions cannot force deterministic activation. A route table is a decision specification, not evidence of host selection.

## 2. Responsibility split

| Layer | Owns | Does not own |
|---|---|---|
| Core Router | Form/operation/scope classification, primary-owner choice, high-level routing and final integration | Specialist craft method or guaranteed host selection |
| This contract | Specialist criteria, dependency order, handoff packet and conflict reconciliation | Replacing Core Router or adding a second coordinator |
| Primary execution owner | Requested artifact and integration of bounded specialist returns | Expanding scope or overruling author authority |
| Individual specialist | Its named craft method and bounded return | Competing end-to-end deliverables |
| `novel-production-qa` | Integrated quality assessment across five dimensions and chapter/arc/whole-novel levels | Automatic rewriting, a universal literary score or mandatory checks after every chapter |
| Historical tests/audits | Release-specific evidence and reusable fixtures | Current behavior unless confirmed by current tests |

For conflicts, follow host safety/permissions, the user's latest explicit scope, factual/source authority, Core Router's owner decision, the author-authority contract, this contract for handoffs, and bounded craft methods.

## 3. Primary-owner boundaries

| Operation | Primary owner | Supporting skills when relevant |
|---|---|---|
| New narrative project lifecycle | `new-story-development` | premise, plot, genre, chapter planning/drafting and factual support |
| Premise only | `premise-lab` | genre craft, story deconstruction |
| Full novel blueprint | `new-story-development` | `novel-outline-engineering` supplies requested blueprint format |
| Constructive plot design / authorized structural repair | `plot-architect` | character, worldbuilding, red-team diagnosis, continuity |
| Read-only adversarial structural audit | `red-team-auditor` | continuity or prose audit only when distinct |
| Chapter sequence from approved structure | `chapter-planner` | serial architecture or continuity when needed |
| New consecutive chapters in an existing work | `new-chapter-continuation` | project intake, canon, voice, chapter prose and continuity |
| Isolated complete chapter | `chapter-drafter` | opening, scene or bounded craft skills |
| Revision of existing prose | `manuscript-revision` | voice editor, continuity and relevant craft |
| One standalone scene | `scene-craft` | dialogue, action or genre specialist |
| Focused prose/reader-experience diagnosis | `narrative-craft-audit` | voice, pacing or relevant craft |
| Integrated multi-dimensional chapter/arc/whole-novel QA | `novel-production-qa` | narrative craft, continuity, red-team, serial craft and relevant specialists; only as needed |
| Continuity validation only | `continuity-validator` | canon manager, project intake |
| Installment / serial architecture | `serial-story-builder` | pacing, chapter planner and continuity |
| Cross-book architecture | `series-planner` | canon and continuity |
| Factual evidence and ethical representation | `true-story-builder` | bounded factual layer for the primary writing owner |
| Webnovel editorial readiness | `webnovel-commercial-readiness` | platform specialist only for named destination rules |
| Current named-platform requirements | `platform-serial-fiction` | relevant writing workflow for scoped adaptation |
| Source inventory | `project-intake` | source integrity audit only for concrete risks |
| Source-integrity/security inspection | `source-integrity-audit` | project intake when inventory is also requested |
| Story Builder package/host audit | `runtime-validation` | current package and live-host evidence references |

## 4. Specialist selection

Select a specialist only when:
1. the request contains a concrete concern within its remit;
2. it contributes a method or evidence check the primary owner does not already cover; and
3. its return can be bounded without creating a competing deliverable.

A topic mention does not automatically trigger a specialist. A local prose edit does not need full project intake, continuity, red-team and whole-novel QA. An integrated QA request uses `novel-production-qa` as the report owner; it may call only the checks needed to answer the five dimensions at the requested scope.

## 5. Dependency order

1. Establish source readiness only if files, versions or authority conflict.
2. Establish narrative form, truth contract, source coverage, canon/evidence status and exact scope.
3. Select one primary execution owner using Core Router.
4. Settle necessary architecture before prose only when the request needs it.
5. Select bounded specialists according to actual dependencies.
6. Integrate findings by root cause; resolve disagreement and label uncertainty.
7. Validate only what is material to the requested scope.
8. Deliver one artifact/report and state material coverage limits.

## 6. Handoff packet

Carry only the project identity/form, task/range/deliverable, source authority/coverage, canon/evidence status, relevant chronology/character and reader knowledge, voice/genre constraints, one bounded question, expected return and downstream dependency.

A specialist returns its finding/method, evidence, confidence/gaps, proposals separated from approved changes and affected dependencies. It does not return a second full outline or a competing chapter draft unless that artifact was independently requested.

## 7. Authority and approval

- Review/critique/stress-test alone is read-only.
- Direct draft/continue/revise requests authorize the requested in-chat work within scope.
- Plan-first/wait instructions must be honored; do not add a redundant pause.
- Prose-only revision preserves events/outcomes; structural changes require authorization at that depth.
- Factual claims cannot be promoted by polished prose or a project record.
- A proposed fictional change is not approved canon until the author's approval process permits it.
- Persistence, publication, sharing, disclosure and external actions require explicit authorization and an available host capability.

## 8. Project-specific material

Project-derived case studies and research overlays are conditional. Use them only for their originating project or when explicitly requested for comparative study. Never transfer another project's characters, events, chronology, mechanics, source gaps or restrictions into unrelated work.

## 9. Validation discipline

Separate static package inspection, tabletop regression and live-host execution. Mark tests `not_run`, retrieval `blocked`, selection `not_observable` or results `inconclusive` when appropriate. Do not claim all skills work, deterministic routing, universal prose quality or formal security certification without evidence.
