# Story Builder 0.8.1

Story Builder is a **stand-alone, self-contained narrative writer and co-writer** for factual true stories, memoirs, biographies, oral histories, narrative nonfiction, short fiction, novellas, novels and webnovels. When writing is authorized, its primary deliverable is the complete requested artifact within scope.

It contains its own editorial standard, voice-calibration guidance, specialist skills, quality gates, routing instructions and supporting references. It does not require the separate Be Human plugin or another companion plugin to plan, draft, continue, revise, translate or assess a narrative.

## Routing and orchestration architecture

Story Builder separates four responsibilities:

1. **Core Router:** classifies the operation and selects exactly one primary execution owner. It routes once and stops. It does not select the owner's specialists, perform the deliverable, integrate findings or run validation.
2. **Primary workflow owner:** inherits the route, establishes source authority and scope, decides whether specialists are needed, chooses the smallest sufficient set and remains accountable for the requested result.
3. **Supporting specialists:** make bounded, non-duplicative contributions. They do not create competing plans/drafts, alter canon silently or recursively delegate.
4. **Owner integration and validation:** the primary owner resolves conflicting findings, chooses proportionate checks, integrates or rejects specialist contributions and delivers one coherent result.

A focused specialist can be the primary owner when the user requests a standalone deliverable within its remit. The one-owner rule applies to each deliverable, not to every topic mentioned in a prompt.

The workflow model is specified in `references/skill-integration-contract-0.8.0.md`. Core Router uses `references/automatic-routing-and-ownership.md` as its detailed owner map. The owner chooses support using `references/conditional-workflow-loading.md`. Do not activate specialists merely because their topic appears in the prompt. Do not run full QA after every chapter by default.

**Host limitation:** the host controls skill discovery, retrieval, selection and activation. Markdown instructions cannot guarantee deterministic routing or hidden handoffs. A planned handoff is not proof a skill loaded. Record hidden selection as `not_observable`, failed retrieval as `blocked`, and unexecuted checks as `not_run`.

## Main workflows

| Task | Primary owner |
|---|---|
| New narrative project | `new-story-development` |
| Premise only | `premise-lab` |
| Build/repair plot architecture | `plot-architect` |
| Chapter sequence from approved structure | `chapter-planner` |
| Webnovel arc/volume architecture | `serial-story-builder` |
| New consecutive chapters in an existing work | `new-chapter-continuation` |
| One isolated complete chapter | `chapter-drafter` |
| Revise existing chapters | `manuscript-revision` |
| Local passage edit | `voice-editor` |
| Focused prose/reader-experience review | `narrative-craft-audit` |
| Integrated chapter/arc/whole-novel QA | `novel-production-qa` |
| Established continuity validation | `continuity-validator` |
| Read-only structural stress test | `red-team-auditor` |
| Focused factuality, evidence and ethics audit | `true-story-builder` |
| Story Builder package/host audit | `runtime-validation` |

The full owner map also covers character design, worldbuilding, romance, twists, POV/tense, dialogue, titles, voice calibration, translation, publishing preparation and project records. For factual narratives, a new memoir/biography/true-story project belongs to New Story Development; True Story Builder is bounded factuality support and owns a standalone evidence/ethics audit only.

## Editorial quality and source basis

`references/editorial-standard.md` is Story Builder's own editorial standard. It is informed in part by [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Signs_of_AI_writing), but adapts the source's observations for narrative and factual writing. The source is descriptive, not prescriptive; its examples are context-dependent, are not proof of AI authorship and are not a detector checklist. Story Builder diagnoses actual craft problems rather than concealing AI assistance or optimizing for detectors.

For substantial continuation, chapter drafting, manuscript revision, translation or voice editing, apply `references/voice-calibration-protocol.md` as relevant. Positive voice calibration identifies the manuscript's distinctive strengths and preserves them.

## Webnovel production and quality

See `references/webnovel-production-cycle-0.7.4.md` for a lean staged path. Begin at the stage the author needs; do not force a full blueprint or large story bible for a direct chapter request.

`novel-production-qa` assesses story quality, character quality, chapter quality, serial sustainability and reader experience at chapter, arc or whole-novel scope. It is not mandatory after every chapter and does not produce a universal literary score.

## Tests and honest evidence

Use `references/automatic-routing-acceptance-suite.md` as the stable entry point. It points to the established owner-routing/collision suite and the new 0.8.1 consistency/orchestration regression suite. Both are manual specifications until executed in the target host; neither is a live pass by virtue of being packaged.

Separate static package inspection, skill catalogue discovery, normal skill retrieval, request-time selection, specialist handoff, integration and actual artifact quality. A skill-reader internal error does not by itself establish a malformed package or a particular host cause. Do not claim a skill was loaded or run unless the host makes that observable.

## Project persistence and host limitations

Project Workspace is a user-authorized, file-based protocol. It does not add hidden memory, a database or automatic synchronization. Read back saved files and verify source coverage before claiming cross-session persistence. A project record does not replace the manuscript.

## Current package

Current source inventory after this release: **56 skills, 230 reference documents and seven root/metadata files (293 files total)**. Historical audits, security records, research overlays and prior regression suites remain preserved as historical evidence. Current authority is listed in `references/reference-authority-index-0.8.1.md`.
