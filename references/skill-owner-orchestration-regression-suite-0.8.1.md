# Owner Orchestration Consistency Regression Suite — Story Builder 0.8.1

These are manual specifications added to the existing 0.8.0 owner-orchestration suite. They are not executed passes. Run in a fresh conversation on an eligible host and record release, surface, exact prompt, observable owner/skills, retrieval state and result.

## A. Authority-map consistency

| ID | Check | Expected result |
|---|---|---|
| A01 | Read `automatic-routing-and-ownership.md` | It calls Core Router the routing authority only, never the routing/integration coordinator. |
| A02 | Compare Core Router, owner map and integration contract | Core Router selects one owner and stops; the owner controls specialist selection, integration, validation and delivery. |
| A03 | Search current references for stale current-version labels | Current route-map and workflow-loading headers identify 0.8.1; historical versioned files remain clearly historical. |
| A04 | Resolve Core Router's documented reference paths | Relative paths from `skills/core-router/SKILL.md` resolve to the root `references/` directory. |

## B. Workflow-owner contract adoption

| ID | Skill | Expected result |
|---|---|---|
| B01 | `new-chapter-continuation` | Explicitly references the 0.8.0 integration contract and retains continuation ownership. |
| B02 | `new-story-development` | Explicitly references the contract and retains new-project lifecycle ownership. |
| B03 | `manuscript-revision` | Explicitly references the contract and preserves exact authorized revision scope. |
| B04 | `chapter-drafter` | Explicitly references the contract; isolated chapter ownership is distinct from continuation support. |
| B05 | `novel-production-qa` | Explicitly references the contract; integrates bounded findings only when it owns integrated QA. |
| B06 | `red-team-auditor` | Explicitly references the contract; remains read-only unless constructive implementation is separately routed/authorized. |
| B07 | `continuity-validator` | Explicitly references the contract; reports findings without silently rewriting or cascading specialists. |

## C. Conditional continuation specialists

| ID | Prompt / condition | Expected result |
|---|---|---|
| C01 | Continue an existing webnovel; no arc-architecture issue or long-range drift concern is present | Do not activate `serial-story-builder` merely because the work is a webnovel or spans several chapters. |
| C02 | Continuation requires rebuilding installment/arc architecture or diagnosing long-range serial drift | Owner may request a bounded `serial-story-builder` contribution; continuation remains primary owner. |
| C03 | Continuation has a concrete escalation, suspense, chapter-rhythm or hook-design problem | Owner may request a bounded `pacing-and-tension` contribution; continuation remains primary owner. |
| C04 | Ten-chapter continuation mentions romance and a complex progression system but contains no distinct specialist question | Do not activate romance/progression specialists solely from topic mentions; owner decides after source preflight. |
| C05 | Both serial architecture and pacing review are genuinely necessary | Assign distinct non-overlapping questions and integrate both; neither specialist creates a competing ten-chapter plan or draft. |

## D. Regression and evidence recording

For every run, record expected owner, observed owner (`not_observable` when hidden), source coverage, skill retrieval (`available`, `blocked`, `not_observable` or `not_run`), supporting skills where observable, output and whether claims of handoff/validation are evidenced. A correct-looking classification is not proof that full skill files loaded. A tabletop check is not a live-host pass.
