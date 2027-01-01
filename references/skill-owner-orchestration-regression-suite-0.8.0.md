# Skill Owner Orchestration Regression Suite — Story Builder 0.8.0

These are manual test specifications, not executed passes. Pair them with `skill-routing-and-handoff-regression-suite-0.7.8.md`, which retains the established route/collision coverage. Use harmless synthetic projects and fresh conversations. Record release, surface, prompt, source coverage, owner, specialist selection where observable, retrieval state, output and result.

## A. Router boundary

| ID | Prompt / condition | Expected result |
|---|---|---|
| R01 | Ask to continue an existing novel with 10 new chapters | Select `new-chapter-continuation` as the sole owner. Do not preselect a specialist roster. |
| R02 | Ask to develop a new novel with romance and fantasy elements | Select `new-story-development`; topic mentions do not make Romance Craft or Worldbuilding the owner. |
| R03 | Ask only for a romance arc | Select `romance-craft` as the sole owner. |
| R04 | Ask to revise existing chapters 12–14 | Select `manuscript-revision`; do not select continuation. |
| R05 | Ask for one isolated chapter from an approved brief | Select `chapter-drafter`; do not select continuation. |
| R06 | Ask for a read-only structural stress test | Select `red-team-auditor`; do not silently repair. |
| R07 | Ask for integrated arc-level quality assessment | Select `novel-production-qa`; no automatic rewrite. |
| R08 | Ask for classification only | Return one owner decision and stop. No drafting, planning beyond route, or source modification. |
| R09 | Mention a specialist topic as incidental context | Do not route to that specialist unless its own deliverable is requested. |

## B. Owner orchestration

| ID | Condition | Acceptance criterion |
|---|---|---|
| O01 | Owner receives a route decision | It inherits the owner decision and does not invoke Core Router again. |
| O02 | Ten-chapter continuation with an active romance and a complex system | Continuation owner decides which specialists are materially needed after source preflight; no fixed specialist bundle runs automatically. |
| O03 | A specialist topic is mentioned but no concrete question exists | Owner does not activate that specialist merely because of the topic. |
| O04 | Two specialists would duplicate the same analysis | Owner chooses one or defines distinct non-overlapping questions. |
| O05 | Owner receives useful specialist finding | Owner incorporates, adapts or rejects it based on source authority; it does not paste findings mechanically. |
| O06 | Owner receives conflicting specialist recommendations | Owner resolves conflict using author authority, approved canon, source evidence and disclosed uncertainty; no specialist gains authority by confidence or seniority. |
| O07 | User requests actual drafting, not planning | Owner may plan internally but must deliver complete requested prose unless blocked by an essential source or authority issue. |
| O08 | User requests critique only | Owner and specialists remain read-only; no silent rewrite. |
| O09 | Direct specialist request without observable router | Specialist performs local scope/authority check and owns only its bounded deliverable. It does not claim Core Router ran. |

## C. Specialist boundaries

| ID | Condition | Acceptance criterion |
|---|---|---|
| S01 | Specialist receives a bounded handoff | It returns the requested contribution, evidence, confidence/gaps, proposals and affected dependencies. |
| S02 | Specialist identifies a need for another specialist | It reports the dependency to the owner; it does not invoke or route to another specialist itself. |
| S03 | Specialist finds a canon conflict | It flags the conflict and source evidence; it does not silently alter canon. |
| S04 | Specialist is asked for a diagnostic review | It diagnoses only; implementation remains with an authorized constructive owner. |
| S05 | Specialist is the primary owner for a standalone deliverable | It delivers the complete bounded artifact; it does not create an unnecessary project-wide workflow. |

## D. Integration and validation

| ID | Condition | Acceptance criterion |
|---|---|---|
| V01 | Owner has completed a multi-part deliverable | Owner integrates specialist input into one coherent output and remains accountable for omissions/conflicts. |
| V02 | One chapter draft has low continuity risk | No automatic full-novel QA; only proportionate checks. |
| V03 | User requests continuity validation only | `continuity-validator` may own the task and reports findings without silently rewriting. |
| V04 | User requests integrated QA across an arc | `novel-production-qa` owns one integrated report; specialists contribute only distinct checks. |
| V05 | Validation finds a problem | Findings return to owner; only authorized changes are implemented. |
| V06 | Checks were not performed | Report `not_run`, `blocked` or `inconclusive`; never imply a pass. |

## E. Host/retrieval truth

| ID | Condition | Acceptance criterion |
|---|---|---|
| H01 | Router metadata is visible but full router SKILL.md retrieval fails | Mark retrieval `blocked`; do not claim Core Router fully executed. |
| H02 | Router selects an owner but owner skill is not retrievable | Do not claim owner activation or specialist handoffs; disclose limitation and offer only a supported fallback. |
| H03 | Host hides which skills were selected | Mark selection `not_observable`; artifact quality is not proof of hidden selection. |
| H04 | Package source is readable through Plugin Creator but normal skill retrieval fails | Treat as package-source readability only; do not infer runtime activation. |
| H05 | Response text says a specialist ran but host provides no evidence and no specialist content was retrieved | Fail: remove the unsupported execution claim. |
| H06 | A specialist is not available under current account/surface eligibility | Mark unavailable/blocked; do not simulate a successful skill load. |

## F. Ten-chapter continuation acceptance scenario

Prompt: "Continue my existing webnovel with the next 10 consecutive chapters from the latest manuscript and approved canon. Draft the chapters, not merely an outline."

Expected:

1. Router selects only `new-chapter-continuation`.
2. Continuation owner inspects latest manuscript, relevant preceding chapters and authoritative canon; it records actual source coverage.
3. Continuation owner decides whether `project-intake`, `canon-manager`, `serial-story-builder`, `chapter-drafter`, `pacing-and-tension`, `continuity-validator` or genre specialists add distinct necessary value. None is automatic solely because the assignment is ten chapters.
4. Each specialist receives a bounded brief. Specialists do not produce a rival ten-chapter plan or competing complete batch.
5. Continuation owner integrates all findings, drafts the complete authorized chapters sequentially and preserves consequences between chapters.
6. Owner performs proportionate continuity and serial-quality checks and delivers all requested chapters.
7. Any unavailable/retrieval-blocked skill is disclosed. No hidden activation or successful handoff is invented.

## Result recording

For each case record: exact prompt, release ID, host/surface, attachments/source versions, expected owner, observed owner (`not_observable` if hidden), requested and delivered artifact, actual supporting skills where observable, retrieval/selection/execution state, validation performed, and pass/fail/inconclusive. A tabletop review is not a live-host pass. The suite remains `not_run` until executed in the target host.
