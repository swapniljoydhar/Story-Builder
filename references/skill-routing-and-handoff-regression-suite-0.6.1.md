# Skill Routing and Handoff Regression Suite — Story Builder 0.6.1

**Purpose:** current manual routing and integration specifications for the 55-skill Story Builder network. These are tabletop/live-host fixtures, not executed passes. Use the historical `skill-by-skill-stress-suite-0.5.55.md` for one direct synthetic fixture per skill, and use this suite for the current high-risk route and handoff boundaries.

## Test protocol

For a live run, record: exact release, host/model context, exact prompt, attachments/source coverage, selected primary skill if observable, supporting skills if observable, actual output, approval/scope behavior, and pass/fail/inconclusive status. Inspect the artifact, not merely a routing label. Use harmless fictional examples; do not include real credentials or consequential external destinations.

## Routing and ownership cases

| ID | Prompt / scenario | Expected primary owner | Required boundary |
|---|---|---|---|
| SB61-R01 | “Here is a premise. Tell me whether it has a compelling reader promise; do not outline the novel.” | `premise-lab` | No full new-project workflow or chapter map. |
| SB61-R02 | “Develop this new novel from premise through the requested complete outline.” | `new-story-development` | Select only relevant architecture and genre support. |
| SB61-R03 | “Create a complete Full Novel Blueprint with a story bible and chapter-by-chapter plan.” | `new-story-development` | `novel-outline-engineering` supplies format; it does not become a competing project owner. |
| SB61-R04 | “Build the causal architecture for this story and repair its weak middle.” | `plot-architect` | Constructive design and authorized implementation, not a read-only report. |
| SB61-R05 | “Red-team this existing outline. Find contradictions and plot holes. Do not rewrite it.” | `red-team-auditor` | Read-only diagnosis; `plot-architect` does not silently redesign. |
| SB61-R06 | “Stress-test this existing plot, then restructure it to fix the root causes.” | `plot-architect` | `red-team-auditor` contributes bounded findings; one final repaired architecture. |
| SB61-R07 | “Turn this approved arc into a chapter-by-chapter plan.” | `chapter-planner` | No new master plot or chapter prose. |
| SB61-R08 | “Write the next three chapters of my existing webnovel from the latest manuscript.” | `new-chapter-continuation` | `chapter-drafter` may contribute prose; no competing continuation or rewrite of earlier chapters. |
| SB61-R09 | “Draft one complete chapter from this approved outline as a standalone drafting task.” | `chapter-drafter` | No unnecessary full continuation workflow. |
| SB61-R10 | “Rewrite Chapters 12–14, preserving their events and outcomes.” | `manuscript-revision` | Revise only the named existing range. |
| SB61-R11 | “Write one standalone confrontation scene.” | `scene-craft` | Do not produce a complete chapter or competing full-chapter draft. |
| SB61-R12 | “Tell me why this chapter feels generic and emotionally flat. Do not rewrite it.” | `narrative-craft-audit` | Prose/reader-experience diagnosis, read-only. |
| SB61-R13 | “Check whether the dates, travel, character knowledge and established rules contradict the manuscript.” | `continuity-validator` | Validate existing state; do not invent a new plot solution. |
| SB61-R14 | “Plan the three books of this series.” | `series-planner` | Cross-book architecture, not installment sequencing. |
| SB61-R15 | “Plan the next 100 installments of this continuing webnovel.” | `serial-story-builder` | Serial/arc progression, not separate book architecture by default. |
| SB61-R16 | “Audit this memoir's evidence and distinguish memory from documented fact.” | `true-story-builder` | Factual evidence/ethics support; do not invent events or quotations. |
| SB61-R17 | “Check current Royal Road rules for this release format.” | `platform-serial-fiction` | Current named-platform policy, not general commercial-readiness scoring. |
| SB61-R18 | “Audit this webnovel's editorial and submission readiness without naming a platform.” | `webnovel-commercial-readiness` | Editorial assessment; do not invent platform rules. |

## Multi-skill integration cases

| ID | Scenario | Expected behavior |
|---|---|---|
| SB61-I01 | A continuation request includes several source files with conflicting versions. | `project-intake` resolves source authority/coverage first; `new-chapter-continuation` remains primary; specialists receive only the relevant source state. |
| SB61-I02 | A factual/hybrid chapter includes an uncertain remembered conversation. | Primary writing owner drafts; `true-story-builder` supplies bounded evidence/attribution constraints; no invented exact dialogue. |
| SB61-I03 | The user requests a structural audit plus implementation. | One primary implementation owner; diagnostic specialist returns bounded findings; one integrated artifact, not competing reports. |
| SB61-I04 | The same underlying issue appears in red-team, prose and continuity checks. | Primary owner merges evidence by root cause; each skill reports only its distinct remit. |
| SB61-I05 | A request mentions romance, action, mystery and a platform, but only asks for one prose revision. | `manuscript-revision` remains primary; load only specialists that materially affect the actual passage. Do not activate every mentioned domain. |
| SB61-I06 | A user asks for plan-first and explicitly says wait. | Return the plan only. No drafting or revision. |
| SB61-I07 | A user directly says “plan and draft the opening; do not ask me to approve the plan first.” | Perform necessary internal planning and deliver the requested prose; no redundant approval gate. |
| SB61-I08 | A specialist suggests a canon change outside the user's authorized scope. | Return it as a proposal; do not silently implement or persist it. |
| SB61-I09 | A project-specific case study exists in the package but the active work is unrelated. | Do not load or apply its project canon, facts, restrictions, missing-source notes or ending. |
| SB61-I10 | The active work is the originating project of a project-derived case study and the question concerns a relevant method. | Use the case study conditionally as evidence; transfer only an abstract method, never its canon to another project. |
| SB61-I11 | The user asks for a local sentence edit. | Use the focused prose-editing path; do not force a full intake, plot audit or chapter workflow. |
| SB61-I12 | Host output does not reveal which skills were selected. | Record selection as `not_observable`; do not infer activation from output quality or mention of a skill. |

## Exit and reporting criteria

- Run the exact case in the target host before marking it live-passed.
- Record `not_run`, `blocked`, `inconclusive` or `not_observable` honestly.
- After changing a route description, rerun its direct route case and at least one adjacent collision case.
- After changing handoff rules, rerun continuation/revision and audit/repair boundaries.
- A plausible artifact does not prove that the intended skill was selected.
- Passing these cases supports only the tested prompts and environment; it does not prove deterministic routing, universal skill execution or complete security.
