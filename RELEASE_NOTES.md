# Story Builder Release Notes

## 0.8.1 — 13 December 2026

- Corrected the primary-owner map: Core Router is the routing authority only; workflow owners select specialists, integrate findings, validate proportionately and deliver.
- Added explicit references to the 0.8.0 owner/specialist integration contract in the seven major workflow-owner skills identified during 0.8.0 testing.
- Added `serial-story-builder` and `pacing-and-tension` to New Chapter Continuation's conditional specialist guidance with concrete activation triggers; neither is mandatory by chapter count or genre label.
- Updated current-version labels in the routing map and conditional workflow guide to 0.8.1.
- Added the 0.8.1 reference authority index, focused architecture errata and consistency regression suite; updated Runtime Validation, README, stable acceptance-suite pointer and manifests.
- Corrected Core Router's relative links to root-level reference documents.
- Preserved all 56 skills, all historical references, plugin identity, private USER scope, keywords and default prompts. No skill was deleted, merged or renamed.
- Static validation and manual test specifications are distinct from live-host behavior. The 0.8.1 consistency suite remains `not_run` until executed on an eligible host. This release does not change Skills plan eligibility or guarantee hidden specialist activation.

## 0.8.0 — 13 December 2026

- Separated the router, primary workflow owner, supporting specialists and validators into four explicit responsibilities.
- Core Router now classifies and selects exactly one primary owner, passes a compact handoff and stops. It no longer preselects supporting specialists or claims responsibility for integration.
- Primary workflow owners now explicitly decide whether specialist help is necessary, choose the smallest sufficient set, integrate or reject bounded findings, select proportionate validation and own the final deliverable.
- Added a specialist return contract: bounded contribution, evidence, confidence/gaps, proposals separated from approved canon, and affected dependencies. Specialists cannot recursively delegate or create competing deliverables.
- Clarified validator behavior: findings return to the owner; validators do not silently rewrite. Full QA is not automatic after every chapter.
- Added `references/skill-integration-contract-0.8.0.md`, `references/skill-owner-orchestration-regression-suite-0.8.0.md`, `references/reference-authority-index-0.8.0.md` and `references/full-plugin-audit-errata-0.8.0.md`.
- Updated the stable routing acceptance entry point, top-level agent instructions, Runtime Validation, README and manifests.
- Preserved all 56 skills, plugin identity, private USER scope, existing default prompts, keywords, app configuration and historical references. No skill was deleted or merged.
- Static package checks are distinct from tabletop and live-host behavior. The 0.8.0 regression suite is a manual specification and remains `not_run` until executed. This release does not change plan eligibility or guarantee that the host loads or activates supporting skills.

## 0.7.9 — 13 December 2026

- Corrected the top-level agent's stale handoff-contract pointer; it now references the same 0.7.8 contract used by Core Router and the README.
- Updated Runtime Validation to identify the 0.7.9 authority index, the current route map and the 0.7.8 routing regression suite as current package authorities.
- Clarified that versioned 0.7.4 QA, prose, persistence and live-host documents remain supporting protocol fixtures, not current package inventories or evidence of 0.7.9 behavior.
- Added a 0.7.9 reference authority index and focused package audit errata.
- Preserved all 56 skills and the full historical reference library. No historical audit, research archive, regression suite or skill was deleted.
- Rechecked inventory, skill folder/frontmatter identity, both manifests, updated authority pointers and package path references.
- This is a static package correction. It does not claim to repair the host's normal skill-reader internal error, force Core Router selection, clear a host cache or trigger re-indexing. Live-host selection and execution tests remain `not_run`/`blocked` until observed.

## 0.7.8 — 13 December 2026

- Corrected factual-narrative routing: New Story Development owns a new memoir, biography, oral history or narrative-nonfiction project; True Story Builder supplies bounded evidence, memory, sourcing and ethics methods.
- Restricted True Story Builder's primary ownership to focused factuality/evidence/attribution/ethical-representation assessments that do not ask it to own the complete project, chapter prose or existing-manuscript revision.
- Aligned the True Story Builder skill description and internal routing section with the owner map to reduce host-matching ambiguity.
- Clarified the trilogy-vs-serial collision fixture: three separate books route to Series Planner; three arcs and their chapter installments inside Book One of a continuing webnovel route to Serial Story Builder.
- Added explicit memoir project vs memoir evidence-audit and biography continuation vs revision collision tests.
- Updated Core Router, route lookup, conditional workflow loading, handoff contract, stable acceptance-suite pointer, README, authority index, audit errata and both manifests.
- Preserved all 56 skills. No skill was deleted or merged; only one existing specialist description and ownership documentation were tightened.
- Static package/source checks and tabletop cases are distinct from live host selection, skill loading and specialist handoffs. The current regression suite remains `not_run` until executed in the target host. This release does not claim to repair the normal skill-reader error.

## 0.7.7 — 13 December 2026

- Completed the Core Router's primary-owner map for focused standalone specialist requests while preserving project/operation owners for whole-project, existing-manuscript and integrated-QA workflows.
- Added explicit routing precedence for existing continuation/revision, isolated chapter/scene, local passage edit, literary translation, integrated QA, new-project lifecycle and focused specialist deliverables.
- Clarified collision boundaries: New Story Development vs standalone craft specialist; chapter continuation vs manuscript revision; scene vs chapter; opening design vs complete chapter draft; focused prose diagnosis vs integrated QA; serial architecture vs cross-book series planning; new-project blueprint vs reusable outline format.
- Removed recursive Core Router instructions from New Story Development, New Chapter Continuation and Manuscript Revision. Selected owners now inherit the route and use local degraded-mode checks when no router decision is observable.
- Updated the default operating instructions to current 0.7.7 references and removed stale 0.7.3 source pointers.
- Added a current handoff contract and a route/handoff regression suite covering project routes, specialist routes, collision pairs, non-recursion, reader failure and hidden-selection handling.
- Updated route lookup, conditional loading, acceptance-suite entry point, README, reference authority index and manifests.
- Preserved all 56 existing skills. No skill was deleted or merged because the skills have distinct bounded responsibilities; the problem was incomplete owner mapping and ambiguous handoffs, not duplicate capability.
- Static package/source checks and tabletop route checks are separate from live host behavior. The regression suite remains `not_run` until executed in the target host. This release does not claim to repair skill-reader errors or guarantee router-first host selection.

## 0.7.6 — 12 December 2026

- Corrected the README package inventory after adding the 0.7.5 versioned reference authority index: 56 skills, 213 references and seven root/metadata files (276 total). The 0.7.4 inventory remains historical. No skill or workflow behavior changed in this documentation-only correction.

## 0.7.5 — 12 December 2026

- Made the editorial system explicitly self-contained inside Story Builder. No separate Be Human plugin or companion plugin is required for drafting, revision, voice review, translation, or narrative QA.
- Reworked `references/editorial-standard.md` as the Story Builder Editorial Standard, retaining established writing-quality principles while expanding task-specific guidance for fiction, webnovels, factual narrative, analysis, citation integrity, formatting and voice preservation.
- Added clear provenance for the influence of Wikipedia's *Signs of AI writing* page and carried over its essential caveats: the page is descriptive rather than prescriptive; its observations are context-bound; surface indicators do not prove AI authorship; and editors should correct underlying craft problems rather than camouflage signals.
- Removed the two remaining in-package Be Human labels from the editorial-standard heading and the Draft quality gate. Existing skills, plugin identity, starter prompts, scope, visibility and host architecture remained unchanged.
- A live isolation test with only Story Builder available remained necessary to verify host-level behavior; no live pass was implied.

## 0.7.4 and earlier

Earlier audits, routing suites, handoff records, research overlays, security records and regression fixtures remain at their original paths and retain their release context. Use `references/reference-authority-index-0.8.0.md` to identify current authority. Historical test specifications are not current live passes.
