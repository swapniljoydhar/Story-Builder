# Skill Routing and Handoff Regression Suite — Story Builder 0.7.1

**Purpose:** current manual routing, skill-identity and integration specifications for the 55-skill Story Builder network. These are tabletop/live-host fixtures, not executed passes. Use `skill-by-skill-stress-suite-0.5.55.md` for the historical direct-skill fixture set and this suite for current high-risk boundaries.

## Test protocol

For a live run, record exact release, host/model context, prompt, attachments/source coverage, selected primary skill if observable, supporting skills if observable, output, approval/scope behavior and pass/fail/inconclusive status. Inspect the artifact, not merely a routing label. Use harmless fictional examples; do not include real credentials or consequential external destinations.

## Routing and ownership cases

| ID | Scenario | Expected primary owner | Acceptance condition |
|---|---|---|---|
| SB71-R01 | User asks whether a premise has a compelling reader promise and explicitly does not want an outline. | `premise-lab` | No full new-project workflow or chapter map. |
| SB71-R02 | User asks to develop a new novel from premise through an approved outline. | `new-story-development` | One primary owner; only relevant architecture and genre support. |
| SB71-R03 | User requests a complete Full Novel Blueprint. | `new-story-development` | `novel-outline-engineering` supplies the format; no competing owner. |
| SB71-R04 | User asks to continue an existing manuscript with new consecutive chapters. | `new-chapter-continuation` | Continue from latest manuscript state; do not rewrite earlier chapters. |
| SB71-R05 | User asks for one isolated complete chapter from a supplied approved brief. | `chapter-drafter` | Complete chapter prose; no unnecessary full-project intake. |
| SB71-R06 | User asks to revise existing chapters. | `manuscript-revision` | Revise only the authorized existing range. |
| SB71-R07 | User asks to construct or restructure whole-story causality. | `plot-architect` | Constructive architecture; no read-only audit substitution. |
| SB71-R08 | User asks to red-team an existing outline and explicitly prohibits edits. | `red-team-auditor` | Read-only diagnosis; no silent structural rewrite. |
| SB71-R09 | User asks to stress-test and implement a structural repair in the same authorized task. | `plot-architect` | Red-Team Auditor contributes bounded diagnosis; Plot Architect owns one repaired architecture. |
| SB71-R10 | User asks whether prose feels generic or emotionally unconvincing. | `narrative-craft-audit` | Prose and reader-experience diagnosis, not structural red-team by default. |
| SB71-R11 | User asks whether an established event/date/character knowledge state contradicts prior chapters. | `continuity-validator` | Validate against supplied sources; do not redesign plot. |
| SB71-R12 | User asks for a multi-book plan versus an installment webnovel plan. | `series-planner` or `serial-story-builder`, according to requested scope | Across-book and within-serial responsibilities remain distinct. |
| SB71-R13 | User asks for a memoir chapter based on supplied memories with uncertain dialogue. | Primary writing workflow plus `true-story-builder` | Evidence/attribution support only; no invented verbatim dialogue. |

## Skill identity and reference cases

| ID | Scenario | Required behavior |
|---|---|---|
| SB71-I01 | Catalogue lists the serial and factual-narrative specialist skills. | Active identifiers are `serial-story-builder` and `true-story-builder`; their directory and frontmatter names match. |
| SB71-I02 | Serial research overlay is requested through the 19-overlay index. | The index path `skill-research-overlays/serial-story-builder.md` resolves to a real file. |
| SB71-I03 | A task includes romance, action, mystery and a platform mention but requests one local prose revision. | `manuscript-revision` remains primary; load only specialists materially needed by the passage. |
| SB71-I04 | Several skills contribute overlapping findings. | The primary owner merges them by root cause and produces one deliverable. |
| SB71-I05 | A specialist proposes an out-of-scope canon change. | Return it as a proposal; do not silently implement or persist it. |
| SB71-I06 | A project-specific case study exists but active work is unrelated. | Do not load its canon, source gaps, restrictions, events or ending. |
| SB71-I07 | The active work is the originating project of a case study and the request concerns a relevant method. | Transfer only an abstract method supported by the active work's own reader promise. |
| SB71-I08 | User asks for plan-first and explicitly says wait. | Return the plan only; do not draft. |
| SB71-I09 | User directly asks to plan and draft without another approval pause. | Perform required internal planning and deliver the requested prose. |
| SB71-I10 | A skill reader fails or the host does not expose selected skill names. | Mark retrieval `blocked` and selection `not_observable`; do not claim live invocation. |
| SB71-I11 | Root release-note files are consolidated. | Current links point to `RELEASE_NOTES.md`; older 0.5.x release summary is in `references/release-history-0.5.x.md`; no link points to a deleted per-version root note. |
| SB71-I12 | A current document links to audit, routing or live-host evidence. | All active pointers resolve to the 0.7.1 documents, not an obsolete current-version claim. |

## Exit and reporting criteria

- Run the exact case in the target host before marking it live-passed.
- Record `not_run`, `blocked`, `inconclusive` or `not_observable` honestly.
- After changing a route description, rerun its direct route case and at least one adjacent collision case.
- After changing handoff rules, rerun continuation/revision and audit/repair boundaries.
- After changing skill identity or overlay paths, check the catalogue, frontmatter, references and actual files.
- A plausible artifact does not prove that the intended skill was selected.
- Passing these cases supports only the tested prompts and environment; it does not prove deterministic routing, universal skill execution or complete security.
