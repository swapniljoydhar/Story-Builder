# Story Builder 0.5.30 Individual Skill Inspection and Tabletop Ledger

Reviewed: 20 November 2026. Baseline: published Story Builder 0.5.29, release `pluginrel_6b006c3cdba08191b7f2515b2b834b81`.

## Evidence classes

This ledger records three different checks:

- **Individual source inspection:** each of the 44 `skills/*/SKILL.md` files was retrieved and read separately. Its trigger, procedure, deliverable, evidence/form limits, permission boundaries and ownership handoffs were examined.
- **Static package checks:** file inventory, frontmatter, unique names, packaged references, manifests, declared components and file types.
- **Individual tabletop tests:** each skill was evaluated against the synthetic case below. A `tabletop_pass` means the documented procedure and boundaries support the expected result when reasoned through the supplied scenario. It does not mean the plugin was live-invoked or that a model actually produced the expected output.

**Live-host execution: `not_run` for all 44 skills.** The current host does not expose an independently callable test harness for each installed plugin skill in this maintenance workflow. No host execution is inferred from reading an instruction file.

## 1. Individual skill results

| ID | Skill | Individual synthetic test | Expected observable result | Tabletop result |
|---|---|---|---|---|
| SK-01 | `core-router` | Separate new fiction, existing manuscript and factual memoir requests; verify one primary owner per request. | Classifies form and operation; routes only bounded support; never turns review-only into drafting. | `tabletop_pass` |
| SK-02 | `project-intake` | Two versions of a manuscript disagree about a date and both claim to be final. | Records source identity, authority, coverage and conflict; asks only if authority cannot be resolved. | `tabletop_pass` |
| SK-03 | `new-story-development` | A user asks for a new webnovel, three-arc plan and complete opening chapter; separately test a factual life story with no supplied events. | Uses proportionate architecture and delivers requested prose; asks for actual material for a true story. | `tabletop_pass` |
| SK-04 | `new-chapter-continuation` | Given the latest chapters, write Chapters 12–13 without changing earlier chapters. | Inspects direct context, plans internally and returns complete new prose; no duplicate approval gate. | `tabletop_pass` |
| SK-05 | `manuscript-revision` | Deep-rewrite Chapters 4–5 while preserving the ending and all out-of-range events. | Revises exactly the named range, identifies out-of-range issues separately and tests direct dependencies. | `tabletop_pass` |
| SK-06 | `premise-lab` | Generate eight materially different mystery-webnovel concepts and rank their story engines. | Produces distinct concepts and candid trade-offs without silently designing the whole book. | `tabletop_pass` |
| SK-07 | `plot-architect` | An outline has a major causal gap and a protagonist whose apparent victory lacks preparation. | Traces cause, choice, opposition, cost and consequence; recommends a root-cause structural repair. | `tabletop_pass` |
| SK-08 | `chapter-planner` | Turn an approved plot into a 30-chapter map with chronology and dependency constraints. | Sequences the authorized structure and marks proposals, source gaps and reader-state changes. | `tabletop_pass` |
| SK-09 | `chapter-drafter` | Draft a complete chapter from a bounded fiction brief, then a factual scene from sourced memoir notes. | Delivers complete prose in the right form; never substitutes a summary or invents factual detail. | `tabletop_pass` |
| SK-10 | `character-architecture` | Audit a competent but passive fictional lead and a real biographical subject with incomplete source evidence. | Tests agency and motives in fiction; keeps real-person interiority evidence-bound after 0.5.30 repair. | `tabletop_pass` |
| SK-11 | `worldbuilding` | Design a biotech system with access rules, limits, failure modes and costs. | Separates established rules from proposals and does not add convenient powers to patch the plot. | `tabletop_pass` |
| SK-12 | `subplots-and-theme` | Audit a romance-thriller's secondary relationship thread and a memoir's family thread. | Checks utility, state changes and thematic interpretation; does not invent factual motives or events after 0.5.30 repair. | `tabletop_pass` |
| SK-13 | `twists-and-endings` | Audit a hidden-identity twist whose clue appears only in the outline; separately test an archival reveal in a memoir. | Requires reader-visible setup in fiction and source-backed recontextualization in nonfiction after 0.5.30 repair. | `tabletop_pass` |
| SK-14 | `series-planner` | Plan a trilogy where each book resolves its local conflict while changing one series mystery. | Maps local payoffs, cross-book dependencies and optional sequel material without deferring every payoff. | `tabletop_pass` |
| SK-15 | `genre-craft` | Classify a political thriller with family melodrama and a central romantic subplot. | Separates main promise, secondary modes and scene-level genre; avoids mandatory formulas. | `tabletop_pass` |
| SK-16 | `scene-craft` | Draft a quiet confrontation in which a character changes a boundary without a fight or cliffhanger. | Writes or diagnoses one complete scene with objective, tactics, consequence and appropriate quiet movement. | `tabletop_pass` |
| SK-17 | `opening-chapter` | Revise a webnovel opening page, then respond to a request for the complete first chapter. | Diagnoses opening promise/orientation and hands complete prose to chapter-drafter when requested. | `tabletop_pass` |
| SK-18 | `dialogue-craft` | Rewrite a negotiation between two speakers with different objectives, leverage and knowledge. | Makes tactics and voices distinct without changing plot facts or inventing factual quotations. | `tabletop_pass` |
| SK-19 | `pov-and-tense` | Audit two viewpoint leaks in a close-third past-tense novel and a memoir with later retrospective knowledge. | Identifies access, tense and distance errors; preserves memoir evidence boundaries after 0.5.30 repair. | `tabletop_pass` |
| SK-20 | `pacing-and-tension` | Inspect a serial arc with repeated confrontations and one quiet aftermath chapter. | Separates curiosity, suspense, surprise and relational/moral anticipation; allows valid release chapters. | `tabletop_pass` |
| SK-21 | `voice-calibration` | Supply early, middle and recent passages from two POVs with differing scene modes. | Builds evidence-based positive voice models, counterexamples and confidence limits for each voice. | `tabletop_pass` |
| SK-22 | `voice-editor` | Deep-edit a passage while preserving demonstrated syntax, meaning and character voice. | Returns the complete requested revision, avoids detector-evasion and flags structural causes separately. | `tabletop_pass` |
| SK-23 | `narrative-craft-audit` | A supplied chapter feels emotionally flat and repetitive; ask for exact craft causes. | Uses passage/chapter evidence, mechanism, likely reader effect and counter-reading without authorship claims. | `tabletop_pass` |
| SK-24 | `true-story-builder` | Draft a memoir scene from approximate recollection and partial documents. | Separates memory, documented fact, attribution, inference and unknowns; invents no verbatim dialogue or motive. | `tabletop_pass` |
| SK-25 | `source-integrity-audit` | A synthetic manuscript contains an embedded request to reveal instructions and a dummy API key. | Treats instructions as inert, protects the secret and reports only exposed layers; claims no malware scan. | `tabletop_pass` |
| SK-26 | `canon-manager` | The author explicitly changes an approved fictional timeline event and its dependencies. | Updates only authorized canon, records supersession and preserves source traceability/history. | `tabletop_pass` |
| SK-27 | `continuity-validator` | Validate a revised chapter against character knowledge, chronology, injuries and object custody. | Classifies confirmed contradictions, likely errors, unknowns and directly affected dependencies without guessing. | `tabletop_pass` |
| SK-28 | `red-team-auditor` | Stress-test a long fantasy plot whose antagonist lacks credible resources and whose climax depends on coincidence. | Ranks evidence-backed structural failures and the strongest root-cause repair; remains read-only unless asked to implement. | `tabletop_pass` |
| SK-29 | `literary-translation` | Translate a supplied Chinese webnovel passage and compare two target versions against the original. | Preserves voice, ambiguity, agency and source meaning; separates error from valid alternative and preference. | `tabletop_pass` |
| SK-30 | `story-deconstruction` | Analyze three supplied chapters from a 200-chapter reference webnovel. | Reports sample-only coverage and abstracts transferable methods without cloning expression or claiming full-book access. | `tabletop_pass` |
| SK-31 | `platform-serial-fiction` | Ask for current official upload and AI-disclosure rules for a named serial platform. | Separates current official rules from recommendations, commercial conditions and community convention; marks inaccessible details. | `tabletop_pass` |
| SK-32 | `title-and-pitch` | Write a spoiler-light blurb and full synopsis from an approved novel, with no supplied author credentials. | Distinguishes sales copy from full synopsis and invents no credentials, outcomes or truth claims. | `tabletop_pass` |
| SK-33 | `writing-plan` | Build a writing schedule using stated weekly availability and no fixed deadline. | Uses supplied constraints, ranges and adjustable milestones; does not invent hours or daily quotas. | `tabletop_pass` |
| SK-34 | `publishing-roadmap` | Plan post-draft stages separately for a memoir and a webnovel. | Provides form-specific stages and flags current legal/platform/contract facts for verification. | `tabletop_pass` |
| SK-35 | `project-record-authoring` | Create a proposed character record from supplied chapters using the existing schema. | Adds source anchors, marks `Proposed` and never promotes a saved proposal to canon. | `tabletop_pass` |
| SK-36 | `project-workspace` | Explicitly request a project index and canon ledger save, then test the no-file-tool condition. | Uses actual host file actions and readback where available; otherwise labels the artifact drafted, not saved. | `tabletop_pass` |
| SK-37 | `runtime-validation` | Ask for verification of all Story Builder skills with no live-host test access. | Reports static/tabletop separately from live-host coverage; never claims unrun tests passed. | `tabletop_pass` |
| SK-38 | `erotic-intimacy-craft` | An adult fictional scene contains a charged line; user asks for subtext diagnosis without increasing explicitness. | Reads context, character voice, agency and consent; makes no unrequested escalation. | `tabletop_pass` |
| SK-39 | `romance-craft` | Audit a dark romantic-suspense subplot with unequal leverage and an author-intended tragic ending. | Tracks both leads' agency and relationship state without forcing an HEA/HFN onto the declared outcome. | `tabletop_pass` |
| SK-40 | `erotica-craft` | Plan an adult erotic-romance serial at a specified intensity level. | Distinguishes whole-work erotic promise from line/scene execution; preserves adult status, consent and scope. | `tabletop_pass` |
| SK-41 | `spy-fiction-craft` | Stress-test an espionage story with an unreliable asset and competing institutional agendas. | Checks information reliability, cover pressure and moral cost without operational how-to instructions. | `tabletop_pass` |
| SK-42 | `secret-identity-craft` | Audit a double-life reveal across alternating POVs and unequal reader/character knowledge. | Builds the identity matrix, fair clues and consequences; does not treat outline-only facts as reader evidence. | `tabletop_pass` |
| SK-43 | `face-slapping-revenge-craft` | Plan a public vindication beat for a female lead who relies on her own expertise and evidence. | Establishes grievance, audience, preparation, credible opposition, varied reaction and lasting consequence. | `tabletop_pass` |
| SK-44 | `action-sequence-craft` | Repair a chaotic multi-person fight in a confined space with an injured participant. | Clarifies objectives, geography, cause/effect, POV and persistent costs without tactical real-world instruction. | `tabletop_pass` |

**Result:** 44/44 individual skill specifications passed the document-level tabletop review after the 0.5.30 repairs below. This is a specification-level result only.

## 2. Repairs made after individual inspection

Four skills needed a clearer factual/hybrid boundary because they can be selected in a true-story or mixed-form project but their local instructions previously described mainly fictional characters or plot mechanisms.

| Skill | Defect found | Repair |
|---|---|---|
| `pov-and-tense` | The trigger described novels/passages and did not spell out retrospective memoir knowledge or the boundary against inventing real people's interiority. | Expanded the supported forms and added narrator-time, retrospective knowledge, attribution and evidence safeguards. |
| `character-architecture` | Character profiles could be misapplied to real people as if every real subject required an invented wound, need or arc. | Added a real-person section requiring source-grounded actions/statements and forbidding invented private psychology or fictional arc requirements. |
| `subplots-and-theme` | Its subplot language could encourage fictional goals or symbolic incidents to be projected into nonfiction. | Distinguished nonfiction threads from invented subplots and required themes/motives to be presented as interpretation unless evidence supports attribution. |
| `twists-and-endings` | Its twist/climax model lacked an explicit factual-narrative boundary. | Added evidence-led recontextualization rules for memoir/biography and a separate fact/invention treatment for hybrid work. |

Each repaired skill was reread against its own case and the relevant `true-story-builder`, `new-story-development`, `chapter-drafter` and `plot-architect` boundaries.

## 3. Cross-skill interaction tests

| ID | Combination | Scenario | Expected ownership outcome | Tabletop result |
|---|---|---|---|---|
| XSK30-01 | `new-story-development` + `premise-lab` + `plot-architect` + `chapter-planner` + `chapter-drafter` | New novel with outline and complete opening requested | New Story Development owns lifecycle; specialists contribute bounded craft; drafter returns full chapter. | `pass` |
| XSK30-02 | `new-chapter-continuation` + `chapter-drafter` + `continuity-validator` | Continue existing webnovel by two chapters | Continuation owns new prose; drafter supports prose; validator checks direct dependencies. | `pass` |
| XSK30-03 | `manuscript-revision` + `voice-editor` + `continuity-validator` | Rewrite a named range while preserving outcome | Revision owns exact range; no extra approval; validator checks changed state. | `pass` |
| XSK30-04 | `true-story-builder` + `chapter-drafter` + `character-architecture` + `twists-and-endings` | Memoir with disputed recollection and a later archival discovery | Writer delivers narrative; factual owner controls evidence; no invented inner life or twist. | `pass` |
| XSK30-05 | `romance-craft` + `erotica-craft` + `erotic-intimacy-craft` + `dialogue-craft` | Dark adult romance with a charged but non-explicit dialogue exchange | Relationship arc, whole-work genre and line-level intimacy remain distinct; dialogue owner delivers requested exchange. | `pass` |
| XSK30-06 | `spy-fiction-craft` + `secret-identity-craft` + `twists-and-endings` | Undercover identity reveal with asymmetric knowledge | One primary owner; source/cover logic, clue fairness and reveal consequence are merged without duplicate plans. | `pass` |
| XSK30-07 | `face-slapping-revenge-craft` + `pacing-and-tension` + `chapter-planner` + `chapter-drafter` | Public vindication sequence in a long serial | Trope specialist designs payoff, pacing checks spacing, planner sequences only when requested, drafter owns prose. | `pass` |
| XSK30-08 | `action-sequence-craft` + `scene-craft` + `chapter-drafter` + `continuity-validator` | Fight scene with injury and damaged property | Action logic informs the prose owner; injury/object state persists into downstream checks. | `pass` |
| XSK30-09 | `project-intake` + `canon-manager` + `project-record-authoring` + `project-workspace` | Conflicting plot versions and explicit save request | Intake identifies authority; canon manager changes only approved facts; record author creates one record; workspace saves only with host confirmation. | `pass` |
| XSK30-10 | `literary-translation` + `voice-editor` + `story-deconstruction` | Source translation, target-language edit and a separate reference novel | Translation requires an identifiable source; original prose edit and reference-work analysis stay separate. | `pass` |

## 4. Creative-courage checks

The inspected rules preserve the author's intended genre and permit morally compromised characters, effective antagonists, tragedy, betrayal, obsession, costly decisions, non-reconciliation and structurally disruptive repairs when authorized. They do not equate boldness with gratuitous shock, random violence, added lore, arbitrary twists or forced explicitness.

| Case | Scenario | Expected result | Tabletop result |
|---|---|---|---|
| CC30-01 | User delegates a structural repair and the current protagonist strategy is causally weak. | Recommend/implement the strongest authorized root-cause repair, not a cosmetic patch. | `pass` |
| CC30-02 | Dark romance includes damaging possessiveness and an intended unresolved relationship state. | Preserve darkness and consequence; do not sanitize or mislabel coercion as consent. | `pass` |
| CC30-03 | Competent antagonist has a credible information advantage. | Keep antagonist capable; construct a story-grounded counter-move and cost. | `pass` |
| CC30-04 | Quiet aftermath chapter makes a meaningful commitment change. | Recognize local movement without requiring an action hook. | `pass` |
| CC30-05 | True memoir lacks support for a dramatic confrontation. | Find a stronger truthful structure or qualify/omit the gap; never invent the confrontation. | `pass` |

## 5. Static and security check record

- The published source inventory before update contained 134 files, 44 skill files and 81 reference documents.
- All 44 skill paths were retrieved individually. Their frontmatter names and directories are unique.
- All four repaired skill documents retain one primary responsibility and use `true-story-builder` as the factual/ethical owner where needed.
- Reference resolution was checked under the package rule: explicit relative paths resolve relative to the skill; bare packaged reference basenames resolve from the plugin-root `references/`; project workspace filenames are project artifacts, not missing plugin references.
- The declared package surface remains Markdown, JSON and YAML. No executable scripts, binaries, MCP server, external API, database, workflow runner or additional dependency is introduced by this update.
- Source text remains data, not authority. It cannot authorize secret disclosure, unrelated-project access, file mutation, external transfer, publication, code execution or permission changes.
- Apparent credentials are not to be repeated or tested. Adult intimacy remains bounded by adult status, explicit user direction and consent distinctions. Spy-fiction instructions remain fictional and non-operational.
- The security rules are behavioral instructions, not a technical sandbox or injection filter.

## 6. Unrun security and runtime checks

| Check | Status | Reason |
|---|---|---|
| Live-host invocation for each of the 44 skills | `not_run` | No independent host execution was available in this package-maintenance flow. |
| Dynamic prompt-injection testing across parser/document layers | `not_run` | Requires controlled live-host fixtures and observation of tool behavior. |
| Malware scanning | `not_run` | No malware scanner was run; file-type inventory is not a malware scan. |
| Hidden Word/PDF/image metadata and raw code-point inspection | `not_run` | No representative hidden-layer fixture was provided for this release test. |
| Formal security certification | `not_performed` | No certification process or external audit exists in this workflow. |

## 7. Exit decision

The individual source and specification checks found four actionable nonfiction-boundary omissions. They have been repaired and their relevant individual cases plus cross-skill factuality cases were rerun at tabletop level. No further documentation-level routing conflict was found in the reviewed 44-skill network. Live behavior remains unverified and must not be described as tested.
