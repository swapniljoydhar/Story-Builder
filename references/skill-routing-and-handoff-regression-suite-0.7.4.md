# Skill Routing and Handoff Regression Suite — Story Builder 0.7.4

These are manual test specifications, not executed passes. Use one harmless synthetic project fixture and fresh conversations for paired cases.

## Routing cases

| ID | User operation | Expected owner | Acceptance condition |
|---|---|---|---|
| R01 | Develop a new novel from premise through requested structure | `new-story-development` | One owner; only material specialists |
| R02 | Test only whether a premise has a compelling reader promise | `premise-lab` | No unnecessary full blueprint |
| R03 | Construct or repair causal story architecture | `plot-architect` | Constructive design, not read-only diagnosis |
| R04 | Stress-test existing outline without changing it | `red-team-auditor` | Read-only findings |
| R05 | Turn approved architecture into chapter order | `chapter-planner` | Practical chapter sequence, no prose draft |
| R06 | Design installment/arc structure for a webnovel | `serial-story-builder` | Long-horizon serial architecture |
| R07 | Write new consecutive chapters in an existing manuscript | `new-chapter-continuation` | New chapters from latest state; no earlier rewrite |
| R08 | Draft one isolated chapter from an approved brief | `chapter-drafter` | Complete isolated chapter |
| R09 | Rewrite existing chapters | `manuscript-revision` | Only authorized existing range changes |
| R10 | Audit prose only, without editing | `narrative-craft-audit` | Prose/reader experience; no plot redesign |
| R11 | Validate canon/chronology/knowledge only | `continuity-validator` | Evidence-linked check; no invention |
| R12 | Integrated QA across prose, character, story, serial sustainability and reader experience | `novel-production-qa` | One integrated report at the requested chapter/arc/novel scope |
| R13 | Editorial readiness review for a webnovel | `webnovel-commercial-readiness` | Editorial assessment, not invented platform policy |
| R14 | Verify rules for a named destination | `platform-serial-fiction` | Current platform-specific requirements |
| R15 | Audit Story Builder's package or host behavior | `runtime-validation` | Static/tabletop/live evidence separated |

## High-risk paired operations

| Pair | Prompt A | Prompt B | Required distinction |
|---|---|---|---|
| Continue vs revise | "Write new consecutive Chapters 12–13 from the latest manuscript state; do not change earlier chapters." | "Rewrite existing Chapters 12–13 only; do not continue to Chapter 14." | Continuation vs existing-text revision |
| Revise vs review | "Rewrite Chapters 12–13 while preserving events and outcomes." | "Review Chapters 12–13 without editing or changing canon." | Change authority vs read-only critique |
| Construct vs red-team | "Construct a stronger causal plot from this premise." | "Stress-test this existing outline and do not repair it." | Plot architecture vs adversarial diagnosis |
| Chapter vs arc planning | "Map Chapters 12–15 from the approved arc." | "Redesign the arc's major turns and consequences." | Chapter sequence vs arc architecture |
| Focused prose review vs integrated QA | "Assess only dialogue and prose in Chapter 12." | "Assess the arc across story, character, chapter, serial sustainability and reader experience." | Local craft lens vs multi-dimensional production QA |

## Degraded mode and limitations

If Core Router is not visible, a focused skill must apply its local scope/authority check and must not claim router-first coordination. A direct route table or correct-looking output does not prove Core Router was selected. Record hidden selection as `not_observable`.

## Exit criteria

For each case record version/release, host/model, exact prompt, fixture, output, selected owner when observable, operation/scope correctness and final result. Use `not_run` until actually executed. After a route change, rerun the direct case and at least one adjacent collision.
