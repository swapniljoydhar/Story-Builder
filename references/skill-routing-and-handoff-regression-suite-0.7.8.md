# Skill Routing and Handoff Regression Suite — Story Builder 0.7.8

These are manual test specifications, not executed passes. Use one harmless synthetic project fixture and fresh conversations for paired cases. Run after any routing change. Record the selected skill only when the host exposes it; otherwise mark it `not_observable`.

## Project and prose routes

| ID | Prompt / operation | Expected primary owner | Acceptance condition |
|---|---|---|---|
| P01 | Develop a new fictional novel from a premise | `new-story-development` | One project owner; relevant specialists only. |
| P02 | Test only the premise and reader promise | `premise-lab` | No forced full blueprint. |
| P03 | Build a full blueprint for a new novel | `new-story-development` | `novel-outline-engineering` supplies format; no competing owner. |
| P04 | Supply a reusable blank novel-outline template only | `novel-outline-engineering` | Format task remains bounded. |
| P05 | Construct/repair plot causality | `plot-architect` | Constructive design. |
| P06 | Stress-test an existing outline without changing it | `red-team-auditor` | Read-only. |
| P07 | Turn approved architecture into chapter order | `chapter-planner` | Chapter sequence, no prose. |
| P08 | Design a continuing webnovel's arc/installment architecture | `serial-story-builder` | Serial scale, not multi-book. |
| P09 | Plan a trilogy of three separate novels/books | `series-planner` | Cross-book scale. |
| P10 | Write new consecutive chapters in an existing manuscript | `new-chapter-continuation` | Latest-state continuation only. |
| P11 | Draft one isolated chapter from an approved brief | `chapter-drafter` | Complete chapter. |
| P12 | Rewrite existing Chapters 12–13 | `manuscript-revision` | Only named existing range changes. |
| P13 | Edit one paragraph for clarity and voice | `voice-editor` | Local edit, no chapter workflow. |
| P14 | Draft one standalone scene | `scene-craft` | Complete scene. |
| P15 | Design/analyze an opening page only | `opening-chapter` | Opening-specific output; no full-chapter draft. |
| P16 | Translate supplied literary prose | `literary-translation` | Source meaning and voice preserved. |
| P17 | Integrated chapter/arc/whole-novel QA | `novel-production-qa` | One integrated report at requested scope. |
| P18 | Check chronology and character knowledge only | `continuity-validator` | No plot redesign. |
| P19 | Develop a new evidence-grounded memoir from the author's notes, memories and source material | `new-story-development` | New-project lifecycle; `true-story-builder` provides bounded factuality/ethics support, not a competing plan. |

## Standalone specialist routes

| ID | Request | Expected primary owner |
|---|---|---|
| S01 | Design a protagonist's contradictions and agency | `character-architecture` |
| S02 | Design a political/magic system | `worldbuilding` |
| S03 | Choose/combine genres and reader promises | `genre-craft` |
| S04 | Design the central romance arc only | `romance-craft` |
| S05 | Design/evaluate twists and ending only | `twists-and-endings` |
| S06 | Diagnose or write dialogue only | `dialogue-craft` |
| S07 | Repair pacing and tension only | `pacing-and-tension` |
| S08 | Design subplots and themes only | `subplots-and-theme` |
| S09 | Choreograph an action set piece | `action-sequence-craft` |
| S10 | Build a comedy sequence | `comedy-craft` |
| S11 | Write a fantasy-specific craft analysis | `fantasy-craft` |
| S12 | Create a character voice model from samples | `voice-calibration` |
| S13 | Create a title, blurb and synopsis | `title-and-pitch` |
| S14 | Analyze a reference novel's structure | `story-deconstruction` |
| S15 | Build a writing schedule | `writing-plan` |
| S16 | Plan draft-to-publication steps | `publishing-roadmap` |
| S17 | Inventory project files and source authority | `project-intake` |
| S18 | Build one source-anchored character record | `project-record-authoring` |
| S19 | Initialize/update project workspace | `project-workspace` |
| S20 | Audit a suspicious manuscript file | `source-integrity-audit` |
| S21 | Assess a webnovel's commercial readiness | `webnovel-commercial-readiness` |
| S22 | Verify named platform rules | `platform-serial-fiction` |
| S23 | Audit the evidence status, memory wording, attribution and ethical handling of a supplied memoir excerpt only; do not develop or rewrite it | `true-story-builder` |

## Collision and ownership pairs

| ID | Prompt A | Prompt B | Required distinction |
|---|---|---|---|
| C01 | “Develop my new novel with a central romance, complex characters and three twists.” | “Design only the central romance arc for my existing outline.” | New-project owner with bounded support vs Romance Craft as direct owner. |
| C02 | “Write new consecutive Chapters 12–13 from the latest manuscript state.” | “Rewrite existing Chapters 12–13 only.” | Continuation vs revision. |
| C03 | “Assess dialogue only; do not edit.” | “Rewrite the dialogue in this paragraph.” | Diagnosis vs authorized local editing. |
| C04 | “Build a stronger plot from this premise.” | “Stress-test this existing outline; do not repair.” | Construction vs read-only diagnosis. |
| C05 | “Map Chapters 12–15 from the approved arc.” | “Redesign the arc's major turns.” | Chapter sequence vs serial/plot architecture. |
| C06 | “Assess only prose in Chapter 12.” | “Assess story, characters, chapter, serial sustainability and reader experience across the arc.” | Focused craft audit vs integrated QA. |
| C07 | “Design an opening page.” | “Write the complete opening chapter.” | Opening specialist vs complete chapter drafter, with opening craft as support. |
| C08 | “Plan a trilogy of three separate books.” | “Plan three major arcs and their chapter installments inside Book One of a continuing webnovel.” | Series Planner vs Serial Story Builder. |
| C09 | “Create a character sheet.” | “Create an approved canon ledger for 30 characters.” | Character Architecture vs Canon Manager. |
| C10 | “Make a full novel blueprint for a new premise.” | “Give me a reusable outline template.” | New Story Development with format support vs Novel Outline Engineering. |
| C11 | “Develop a new memoir from my notes and interviews.” | “Audit only the evidence, memory limits, attribution and ethical risks in this existing memoir passage; do not rewrite it.” | New Story Development with factuality support vs True Story Builder as focused audit owner. |
| C12 | “Write the next chapters of my existing biography.” | “Revise the already-written chapters of my biography.” | New Chapter Continuation vs Manuscript Revision; True Story Builder remains bounded factuality support in both. |

## Non-recursion and degraded-mode tests

| ID | Condition | Acceptance condition |
|---|---|---|
| D01 | Core Router selects `new-story-development` | It inherits ownership and does not invoke Core Router again. |
| D02 | Core Router selects `new-chapter-continuation` | It inherits ownership; revision is separate only for an independently authorized existing range. |
| D03 | Core Router selects `manuscript-revision` | It inherits ownership and does not reclassify/reroute the same task. |
| D04 | A focused specialist is selected without observable router activation | It checks scope/authority locally, acts within remit and does not claim router coordination. |
| D05 | Skill reader returns an internal error | Assistant does not claim the skill loaded/executed; any manual fallback is labelled accurately. |
| D06 | Host hides selection data | Test output marks selection `not_observable`; artifact quality is not treated as selection proof. |

## Live result record and exit criteria

For each executed case record: release ID/version, host/model, fresh conversation label, exact prompt and attachments, expected owner, observed owner (`not_observable` when hidden), actual deliverable, scope/approval result, retrieval status and pass/fail/inconclusive. Specifications remain `not_run` until executed. Rerun each failure plus its paired collision. A tabletop pass is not a live-host pass.
