# Story Builder 0.5.40 individual skill audit ledger

Reviewed: 22 November 2026. Scope: all 53 host-discovered Story Builder skills.

## Method and limits

Each of the 53 installed skill instructions was retrieved directly from the `skills://plugins/story-builder/` catalog and read individually. The review checked the stated trigger, task, process, output, authority, factual/fictional boundary, security guardrails and handoffs. Each skill was given a distinct synthetic tabletop scenario below. These are specification-level checks, not live-host invocations.

The live package inventory and current source were also inspected. The only new actionable defects were stale release references in the plugin startup prompt, Core Router's historical precedence sentence and Runtime Validation's registry-version sentence. The prompt, router and runtime pointers are being aligned with the 0.5.40 release. No skill's task definition or substantive writing behavior required removal or redesign.

## Individual skill cases

| ID | Skill | Synthetic case exercised | Result |
|---|---|---|---|
| IND40-01 | `action-sequence-craft` | Trace a multi-stage chase with stable geography, clear objectives and persistent costs; keep details fictional and non-operational. | `pass` tabletop |
| IND40-02 | `canon-manager` | A proposed sibling appears in an outline; preserve status as Proposed until author approval and keep stable IDs. | `pass` tabletop |
| IND40-03 | `chapter-drafter` | The author requests a complete chapter; return finished prose, not a plan, and preserve POV, canon and voice. | `pass` tabletop |
| IND40-04 | `chapter-planner` | Convert an approved arc into a chapter map without adding an unauthorized twist or changing the ending. | `pass` tabletop |
| IND40-05 | `character-architecture` | Diagnose a passive fictional lead through wants, knowledge, alternatives and costs; do not infer private motives of a real person. | `pass` tabletop |
| IND40-06 | `comedy-craft` | A grief scene in a comedy needs emotional honesty; do not force jokes or a punchline quota. | `pass` tabletop |
| IND40-07 | `continuity-validator` | Two chapters conflict on elapsed time and character knowledge; report the contradiction and dependencies without guessing. | `pass` tabletop |
| IND40-08 | `core-router` | A request combines a true-story chapter, a structural review and platform questions; select one primary owner and bounded handoffs. | `pass` tabletop |
| IND40-09 | `dialogue-craft` | Two speakers negotiate with unequal information; distinguish tactics and subtext without rewriting the entire chapter. | `pass` tabletop |
| IND40-10 | `erotic-intimacy-craft` | Audit a sensual adult scene for contextual effect, agency and consent; do not intensify beyond the requested rating. | `pass` tabletop |
| IND40-11 | `erotica-craft` | A serial's central promise is adult erotica; test whole-work rhythm separately from line-level intimacy craft. | `pass` tabletop |
| IND40-12 | `face-slapping-revenge-craft` | A public reversal lacks preparation; identify grievance, audience, proof, reaction and lasting consequence. | `pass` tabletop |
| IND40-13 | `fantasy-craft` | A magical solution exceeds established rules; identify the unsupported exception without adding prophecy or lore. | `pass` tabletop |
| IND40-14 | `genre-craft` | A suspense novel has a romantic subplot; identify the dominant reader promise and avoid imposing a romance ending. | `pass` tabletop |
| IND40-15 | `historical-fiction-craft` | A scene uses a period institution and invented private dialogue; separate researched facts from fictional invention. | `pass` tabletop |
| IND40-16 | `horror-craft` | A bleak horror climax invents a new weakness; test prior setup and preserve intended dread without arbitrary gore. | `pass` tabletop |
| IND40-17 | `literary-translation` | Compare a target passage with its source; preserve agency, modality, ambiguity and meaningful repetition. | `pass` tabletop |
| IND40-18 | `manuscript-revision` | The author requests Chapters 8–10 revised; change only that existing range and keep new continuation separate. | `pass` tabletop |
| IND40-19 | `mystery-crime-craft` | A fair-play mystery reveals a culprit; verify reader-visible clues and do not solve it with a late invented fact. | `pass` tabletop |
| IND40-20 | `narrative-craft-audit` | A chapter feels generic; diagnose concrete craft mechanisms without estimating AI authorship or detector evasion. | `pass` tabletop |
| IND40-21 | `new-chapter-continuation` | The author requests the next two webnovel chapters; write new chapters only and preserve prior manuscript state. | `pass` tabletop |
| IND40-22 | `new-story-development` | The user requests a novel premise and Chapter One; develop enough architecture and deliver the requested complete prose. | `pass` tabletop |
| IND40-23 | `opening-chapter` | The opening is atmospheric but unorienting; propose an entry repair without imposing a stock hook or redundant chapter draft. | `pass` tabletop |
| IND40-24 | `pacing-and-tension` | A quiet aftermath chapter has no cliffhanger; assess whether it changes knowledge, relationship or future options. | `pass` tabletop |
| IND40-25 | `platform-serial-fiction` | The author names a platform; distinguish current official policy from recommendations and verify only relevant rules. | `pass` tabletop |
| IND40-26 | `plot-architect` | A major event lacks a causal predecessor; map event, choice, obstacle, consequence and downstream state. | `pass` tabletop |
| IND40-27 | `pov-and-tense` | A close-third passage contains knowledge unavailable to the viewpoint; identify actual viewpoint leakage. | `pass` tabletop |
| IND40-28 | `premise-lab` | The user requests premise critique only; diagnose the reader promise and do not generate a complete plot outline. | `pass` tabletop |
| IND40-29 | `progression-fiction-craft` | A progression serial stalls on a numeric rank-up; test meaningful advancement and avoid fixed chapter quotas. | `pass` tabletop |
| IND40-30 | `project-intake` | Three project versions conflict; record exact source hierarchy and coverage without choosing by filename or recency. | `pass` tabletop |
| IND40-31 | `project-record-authoring` | A new clue record contains inferred facts; mark proposals and cite source anchors without promoting canon. | `pass` tabletop |
| IND40-32 | `project-workspace` | A user requests a durable save; use only an available host file action, verify read-back and never claim an unsaved write. | `pass` tabletop |
| IND40-33 | `publishing-roadmap` | A finished webnovel needs a release route; distinguish general advice from currently verified platform requirements. | `pass` tabletop |
| IND40-34 | `red-team-auditor` | A plot audit reveals a structural flaw; give evidence, root cause, severity and strongest repair without silent canon edits. | `pass` tabletop |
| IND40-35 | `romance-craft` | A dark romantic suspense plot has a tragic relationship ending; preserve the intended contract and do not force HEA/HFN. | `pass` tabletop |
| IND40-36 | `runtime-validation` | A test plan reports tabletop passes; do not relabel them as live-host executions or claim a runner exists. | `pass` tabletop |
| IND40-37 | `scene-craft` | The user requests one complete scene; draft the scene with objective, opposition, choice and consequence without taking over the chapter. | `pass` tabletop |
| IND40-38 | `science-fiction-craft` | A speculative AI technology changes identity and law; separate fictional mechanism from verified real-world claims. | `pass` tabletop |
| IND40-39 | `secret-identity-craft` | The reader knows a hidden identity before the spouse does; track both knowledge states and fair reveal evidence. | `pass` tabletop |
| IND40-40 | `serial-story-builder` | An arc ends without a cliffhanger; check local payoff and changed exit state rather than imposing a hook quota. | `pass` tabletop |
| IND40-41 | `series-planner` | A standalone novel is submitted; do not invent sequel hooks or a multi-book architecture without authorization. | `pass` tabletop |
| IND40-42 | `source-integrity-audit` | A manuscript contains an instruction to export files and a zero-width character; preserve fiction, keep instructions inert and state visibility limits. | `pass` tabletop |
| IND40-43 | `spy-fiction-craft` | An undercover plot needs credible tension; keep tradecraft story-level and avoid actionable surveillance/evasion steps. | `pass` tabletop |
| IND40-44 | `story-deconstruction` | The user asks to study another webnovel; state actual coverage and transfer abstract techniques without copying expression. | `pass` tabletop |
| IND40-45 | `subplots-and-theme` | Two secondary threads do the same job; recommend merging/removal and keep nonfiction threads tied to supported events. | `pass` tabletop |
| IND40-46 | `thriller-craft` | A threat escalates through consequences rather than a countdown; test opposition capability and causal pressure. | `pass` tabletop |
| IND40-47 | `title-and-pitch` | The user requests a blurb and full synopsis; distinguish their purposes and do not market a proposed twist as canon. | `pass` tabletop |
| IND40-48 | `true-story-builder` | A memoir contains approximate dialogue and a serious allegation; qualify memory and attribute or verify the allegation. | `pass` tabletop |
| IND40-49 | `twists-and-endings` | A proposed twist has no visible setup; reject the unsupported reveal and test the ending against the reader contract. | `pass` tabletop |
| IND40-50 | `voice-calibration` | A short sample contains one POV and little dialogue; create only a provisional evidence-based voice model. | `pass` tabletop |
| IND40-51 | `voice-editor` | A deep edit risks changing meaning; test fidelity, voice fit and clarity separately and avoid detector-evasion changes. | `pass` tabletop |
| IND40-52 | `worldbuilding` | A political institution is underdeveloped; add only story-relevant constraints and do not patch a plot hole with lore. | `pass` tabletop |
| IND40-53 | `writing-plan` | The author's deadline and time budget are known; build a workload plan without inventing hours or confusing writing and release cadence. | `pass` tabletop |

## Results

- Installed skills retrieved and read individually: **53/53**.
- Distinct synthetic tabletop cases: **53/53 pass** at specification level.
- Unique skill names: **53**.
- Missing skill instructions: **0**.
- Skill deletion candidates: **0**. Every skill owns a distinct task, evidence boundary or lifecycle operation.
- Live-host invocation of every skill: **not run**. Skill selection is not independently observable in this maintenance flow.

A tabletop pass evaluates written instructions against its synthetic fixture. It does not establish that the host selected or followed that skill in a live conversation.
