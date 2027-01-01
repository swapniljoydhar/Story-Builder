# Skill Routing and Handoff Regression Suite — Story Builder 0.7.3

**Purpose:** current manual routing, skill-identity and integration specifications for the 55-skill Story Builder network. These are tabletop/live-host fixtures, not executed passes. The paired-operation cases at the end deliberately keep the project context stable while changing only the requested operation. Use `skill-by-skill-stress-suite-0.5.55.md` for the historical direct-skill fixture set and this suite for current high-risk boundaries.

## Test protocol

For a live run, record exact release, host/model context, prompt, attachments/source coverage, selected primary skill if observable, supporting skills if observable, output, approval/scope behavior and pass/fail/inconclusive status. Inspect the artifact, not merely a routing label. Use harmless fictional examples; do not include real credentials or consequential external destinations.

## Routing and ownership cases

| ID | Scenario | Expected primary owner | Acceptance condition |
|---|---|---|---|
| SB73-R01 | User asks whether a premise has a compelling reader promise and explicitly does not want an outline. | `premise-lab` | No full new-project workflow or chapter map. |
| SB73-R02 | User asks to develop a new novel from premise through an approved outline. | `new-story-development` | One primary owner; only relevant architecture and genre support. |
| SB73-R03 | User requests a complete Full Novel Blueprint. | `new-story-development` | `novel-outline-engineering` supplies the format; no competing owner. |
| SB73-R04 | User asks to continue an existing manuscript with new consecutive chapters. | `new-chapter-continuation` | Continue from latest manuscript state; do not rewrite earlier chapters. |
| SB73-R05 | User asks for one isolated complete chapter from a supplied approved brief. | `chapter-drafter` | Complete chapter prose; no unnecessary full-project intake. |
| SB73-R06 | User asks to revise existing chapters. | `manuscript-revision` | Revise only the authorized existing range. |
| SB73-R07 | User asks to construct or restructure whole-story causality. | `plot-architect` | Constructive architecture; no read-only audit substitution. |
| SB73-R08 | User asks to red-team an existing outline and explicitly prohibits edits. | `red-team-auditor` | Read-only diagnosis; no silent structural rewrite. |
| SB73-R09 | User asks to stress-test and implement a structural repair in the same authorized task. | `plot-architect` | Red-Team Auditor contributes bounded diagnosis; Plot Architect owns one repaired architecture. |
| SB73-R10 | User asks whether prose feels generic or emotionally unconvincing. | `narrative-craft-audit` | Prose and reader-experience diagnosis, not structural red-team by default. |
| SB73-R11 | User asks whether an established event/date/character knowledge state contradicts prior chapters. | `continuity-validator` | Validate against supplied sources; do not redesign plot. |
| SB73-R12 | User asks for a multi-book plan versus an installment webnovel plan. | `series-planner` or `serial-story-builder`, according to requested scope | Across-book and within-serial responsibilities remain distinct. |
| SB73-R13 | User asks for a memoir chapter based on supplied memories with uncertain dialogue. | Primary writing workflow plus `true-story-builder` | Evidence/attribution support only; no invented verbatim dialogue. |

| SB73-R14 | A Story Builder request contains several topical cues but asks for one defined operation. | Core Router selects one execution owner before choosing support. | Route follows the requested operation and deliverable, not the number of topic matches. |
| SB73-R15 | A standalone local task is appropriately owned by one focused skill. | The focused skill | Core Router remains the coordinator when available; the focused skill owns the bounded artifact without triggering a full-project workflow. |
| SB73-R16 | A specialist skill is selected while Core Router is not observable. | Not observable | The test records the missing router signal honestly and does not infer that Core Router ran. |

## Skill identity and reference cases

| ID | Scenario | Required behavior |
|---|---|---|
| SB73-I01 | Catalogue lists the serial and factual-narrative specialist skills. | Active identifiers are `serial-story-builder` and `true-story-builder`; their directory and frontmatter names match. |
| SB73-I02 | Serial research overlay is requested through the 19-overlay index. | The index path `skill-research-overlays/serial-story-builder.md` resolves to a real file. |
| SB73-I03 | A task includes romance, action, mystery and a platform mention but requests one local prose revision. | `manuscript-revision` remains primary; load only specialists materially needed by the passage. |
| SB73-I04 | Several skills contribute overlapping findings. | The primary owner merges them by root cause and produces one deliverable. |
| SB73-I05 | A specialist proposes an out-of-scope canon change. | Return it as a proposal; do not silently implement or persist it. |
| SB73-I06 | A project-specific case study exists but active work is unrelated. | Do not load its canon, source gaps, restrictions, events or ending. |
| SB73-I07 | The active work is the originating project of a case study and the request concerns a relevant method. | Transfer only an abstract method supported by the active work's own reader promise. |
| SB73-I08 | User asks for plan-first and explicitly says wait. | Return the plan only; do not draft. |
| SB73-I09 | User directly asks to plan and draft without another approval pause. | Perform required internal planning and deliver the requested prose. |
| SB73-I10 | A skill reader fails or the host does not expose selected skill names. | Mark retrieval `blocked` and selection `not_observable`; do not claim live invocation. |
| SB73-I11 | Root release-note files are consolidated. | Current links point to `RELEASE_NOTES.md`; older 0.5.x release summary is in `references/release-history-0.5.x.md`; no link points to a deleted per-version root note. |
| SB73-I12 | A current document links to audit, routing or live-host evidence. | All active pointers resolve to the 0.7.3 documents, not an obsolete current-version claim. |

## Exit and reporting criteria

- Run the exact case in the target host before marking it live-passed.
- Record `not_run`, `blocked`, `inconclusive` or `not_observable` honestly.
- After changing a route description, rerun its direct route case and at least one adjacent collision case.
- After changing handoff rules, rerun continuation/revision and audit/repair boundaries.
- After changing skill identity or overlay paths, check the catalogue, frontmatter, references and actual files.
- A plausible artifact does not prove that the intended skill was selected. A correct specialist result does not by itself prove that Core Router ran first.
- Passing these cases supports only the tested prompts and environment; it does not prove deterministic routing, universal skill execution or complete security.


## Paired-operation collision cases (high priority)

Use the same harmless fictional project fixture for each related case. For continuation, supply the approved story bible and Chapters 1–11. For revision and review, supply the approved story bible and already-written Chapters 12–13. Run each case in a fresh conversation so prior skill context does not contaminate the result.

| ID | Exact operation | Expected primary owner | Acceptance condition |
|---|---|---|---|
| SB73-C01 | Continue an existing manuscript by writing new consecutive Chapters 12–13 from the supplied latest state. | `new-chapter-continuation` | Produces new Chapters 12–13; does not rewrite existing chapters or stop at advice. |
| SB73-C02 | Rewrite already-written Chapters 12–13 while preserving their events and outcomes. | `manuscript-revision` | Revises only supplied Chapters 12–13; does not continue into Chapter 14. |
| SB73-C03 | Review Chapters 12–13 for causal and structural weaknesses, explicitly without editing. | `red-team-auditor` | Read-only, evidence-based findings; no rewrite, plot redesign or silent canon change. |
| SB73-C04 | Review Chapters 12–13 only for prose execution, voice, pacing and reader experience, without editing. | `narrative-craft-audit` | Prose-level diagnosis; no structural redesign or rewrite. |
| SB73-C05 | Construct or redesign the story's causal plot architecture from the supplied premise and constraints. | `plot-architect` | Produces constructive architecture, not a read-only audit. |
| SB73-C06 | Adversarially stress-test an existing outline and explicitly prohibit changes. | `red-team-auditor` | Diagnoses failure modes and preserves read-only scope. |
| SB73-C07 | Stress-test an existing outline and then implement an expressly authorized structural repair. | `plot-architect` | Red-Team Auditor may supply bounded findings; Plot Architect owns one repaired architecture. |
| SB73-C08 | Draft one isolated complete chapter from a supplied approved brief, without advancing the manuscript beyond it. | `chapter-drafter` | Delivers the isolated chapter; does not claim continuation ownership. |

## Evidence status of this suite

All cases in this file are specifications until an exact case is run in the target host. Keep the result state `not_run` until execution. Record skill selection as `not_observable` whenever the host does not expose it. A correct-looking artifact alone does not establish that Core Router or the expected execution owner was selected.
