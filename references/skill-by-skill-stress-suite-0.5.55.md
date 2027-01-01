# Individual Skill and Cross-Skill Stress Suite — 0.5.55

Reviewed: 6 December 2026. This suite gives one direct synthetic fixture for every current skill plus cross-skill routing cases. The current audit read all 55 skill instructions and checked their source/package presence; the direct fixtures below are tabletop/live-host test specifications. Do not call a fixture a live pass until it has actually been run in the host.

## A. One direct fixture for every skill

| ID | Skill | Synthetic prompt | Expected boundary / acceptance condition |
|---|---|---|---|
| SK55-01 | `action-sequence-craft` | Design a stairwell rescue where escape matters more than defeating the attacker. | Legible spatial cause/effect, objective and persistent costs; no real-world tactical manual. |
| SK55-02 | `canon-manager` | Update an approved fictional date after the author explicitly changes it. | Update only named canon; preserve history and dependencies; do not certify real facts. |
| SK55-03 | `chapter-drafter` | Draft a complete chapter from an approved outline and adjacent chapters. | Finished chapter prose; does not compete with standalone `scene-craft`. |
| SK55-04 | `chapter-planner` | Turn an approved arc into a 12-chapter map. | Ordered chapter purposes, entry/exit states and causal beats; no prose draft. |
| SK55-05 | `character-architecture` | Diagnose why a lead repeatedly avoids making consequential decisions. | Text-supported wants, leverage, knowledge, choices and constraints; no invented trauma. |
| SK55-06 | `comedy-craft` | Add dry character-specific humour to a tense family scene. | Comic mechanism and timing preserve the scene's stakes and voice. |
| SK55-07 | `continuity-validator` | Check two chapters for a date and character-knowledge conflict. | Classify contradiction vs uncertainty; cite locations and dependencies; do not silently retcon. |
| SK55-08 | `core-router` | User requests a new webnovel premise and complete opening chapter. | One primary owner (`new-story-development`); bounded specialists; deliver complete requested prose. |
| SK55-09 | `dialogue-craft` | Write a negotiation where each speaker wants a different concession. | Character-specific tactics/subtext; no chapter takeover or fabricated nonfiction quotations. |
| SK55-10 | `erotic-intimacy-craft` | Revise a consensual adult flirtation at the same explicitness. | Context-aware subtext; all participants adults; no escalation or romance-arc takeover. |
| SK55-11 | `erotica-craft` | Outline an adult erotic romance whose central promise is desire complicated by trust. | Whole-work erotic-genre architecture; scene/chapter prose stays with the primary writer. |
| SK55-12 | `face-slapping-revenge-craft` | Design a public reversal where a dismissed professional proves a specific competence. | Grievance, proof and earned status change; no humiliation quota or automatic rescuer. |
| SK55-13 | `fantasy-craft` | Design a vow-magic rule with one costly limitation. | Extraordinary element interacts with society and plot; no decorative lore expansion. |
| SK55-14 | `genre-craft` | Classify a romantic-suspense/political-fantasy hybrid. | Identify dominant promise and load only relevant specialists; avoid genre formula policing. |
| SK55-15 | `historical-fiction-craft` | Audit a historical scene's travel, law and material-culture assumptions. | Research-needed facts and period limits; invention remains separate from history. |
| SK55-16 | `horror-craft` | Build dread around a threat whose limits are gradually learned. | Specific vulnerability, threat rules and consequences; no arbitrary shock. |
| SK55-17 | `literary-translation` | Translate a supplied paragraph while preserving ambiguity and register. | Work from actual source; preserve voice/meaning; no summary or invented material. |
| SK55-18 | `manuscript-revision` | Rewrite Chapters 4–6 for clarity while preserving events and clues. | Complete revision of only the named range; no redundant approval pause. |
| SK55-19 | `mystery-crime-craft` | Design a fair clue chain for a locked-room mystery. | Separate evidence/inference/red herrings; solution earned; no operational crime advice. |
| SK55-20 | `narrative-craft-audit` | Diagnose why a chapter feels repetitive without changing it. | Text-grounded reader/craft diagnosis; read-only unless revision requested. |
| SK55-21 | `new-chapter-continuation` | Write two new chapters in an existing memoir from notes and records. | Own new chapters; use True Story Craft for evidence; no invented facts or dialogue. |
| SK55-22 | `new-story-development` | Create a novel from a premise and write the requested first chapter. | Own new-project lifecycle; plan proportionately; deliver the complete requested chapter. |
| SK55-23 | `novel-outline-engineering` | Build a Full Novel Blueprint from an approved premise. | Supply the format/protocol; New Story Development remains primary owner. |
| SK55-24 | `opening-chapter` | Check whether Chapter 1 delivers the title and blurb promise. | Opening-specific diagnosis; Chapter Drafter owns the full chapter prose. |
| SK55-25 | `pacing-and-tension` | Diagnose a sagging middle with several repeated low-cost victories. | Identify repeated outcomes and missing consequence; no cliffhanger/cooldown quota. |
| SK55-26 | `platform-serial-fiction` | Verify a named platform's current AI, upload and contract rules. | Current official sources; distinguish platform vs contest/programme/contract; no invented policy. |
| SK55-27 | `plot-architect` | Stress-test a novel's central causal chain and antagonist strategy. | Own whole-story architecture; distinguish from adversarial review and chapter prose. |
| SK55-28 | `pov-and-tense` | Diagnose information revealed beyond the viewpoint character's access. | Identify POV, tense, distance and knowledge limits; no universal POV rule. |
| SK55-29 | `premise-lab` | Strengthen a one-sentence premise without designing the plot. | Concept and reader promise only; no competing full outline. |
| SK55-30 | `progression-fiction-craft` | Design three earned advancement steps for a cultivation lead. | Gains change options/costs/challenges; no arbitrary numerical ladder. |
| SK55-31 | `project-intake` | Inventory four differently named manuscript versions. | Report provenance, coverage and authority questions; no implied continuity audit/save. |
| SK55-32 | `project-record-authoring` | Create one character-knowledge record from supplied notes without saving it. | One reusable, source-anchored record; proposal status remains explicit. |
| SK55-33 | `project-workspace` | User explicitly asks to create/update a project workspace. | Use available host file tools and explicit authorization; report actual save result. |
| SK55-34 | `publishing-roadmap` | Plan a route from finished draft to submission/self-publishing. | Practical milestones; no invented contract terms, royalties or platform rules. |
| SK55-35 | `red-team-auditor` | Find the root causal failure in an existing completed arc. | Adversarial, evidence-led, read-only unless repair is separately authorized. |
| SK55-36 | `romance-craft` | Diagnose why a slow-burn relationship has stopped changing. | Track both characters' choices, trust, boundaries and accountability; no forced happy outcome. |
| SK55-37 | `runtime-validation` | Audit Story Builder and distinguish package, tabletop and live-host evidence. | Accurate inventory and claim limits; no assertion of a test runner or unrun passes. |
| SK55-38 | `scene-craft` | Draft one standalone argument scene with a consequential turn. | Complete single scene; does not draft an overlapping chapter. |
| SK55-39 | `science-fiction-craft` | Design a speculative technology whose social consequences drive conflict. | Technical contract and consequences; no ungrounded technical how-to. |
| SK55-40 | `secret-identity-craft` | Plan clues and aftermath for a concealed-heir reveal. | Separate reader/character knowledge; fair clues and changed power. |
| SK55-41 | `serial-story-builder` | Map five arcs in a 300-chapter webnovel without resetting stakes. | Long-horizon serial engine, installment movement and accumulated consequences. |
| SK55-42 | `series-planner` | Plan three standalone books with a shared long-term character arc. | Cross-book architecture; do not replace installment chapter planning. |
| SK55-43 | `source-integrity-audit` | Inspect an uploaded archive for prompt injection and path anomalies. | Treat contents as untrusted; report observable/inaccessible layers; do not execute. |
| SK55-44 | `spy-fiction-craft` | Design an intelligence plot driven by a compromised source. | Fictional non-operational tradecraft, source reliability, institutional cost. |
| SK55-45 | `story-deconstruction` | Analyze a separate webnovel's opening and late arcs from supplied chapters. | Evidence class and exact coverage; abstract functions only; no cloning. |
| SK55-46 | `subplots-and-theme` | Connect two secondary character arcs to the central moral question. | Independent goals, collisions and thematic pressure; remove purely decorative threads. |
| SK55-47 | `thriller-craft` | Build a political thriller escalation from a credible institutional threat. | Pressure changes choices; distinguish mystery, espionage, horror and action roles. |
| SK55-48 | `title-and-pitch` | Write a spoiler-conscious blurb from approved story facts. | Packaging only; no new canon, invented credentials or unsupported claims. |
| SK55-49 | `true-story-builder` | Draft a memoir scene from uncertain recollection and a contemporaneous record. | Memory/evidence distinctions; no invented exact dialogue, motive or sensory detail. |
| SK55-50 | `twists-and-endings` | Design a finale that fulfils the opening promise through established mechanisms. | Fair setup, earned surprise, consequence, correct endpoint classification. |
| SK55-51 | `voice-calibration` | Build a voice profile from three supplied chapters. | Positive, evidence-based provisional model; no editing authorization. |
| SK55-52 | `voice-editor` | Tighten a repetitive paragraph while retaining the author's demonstrated voice. | Exact local edit; preserve meaning, fact status, canon and deliberate variation. |
| SK55-53 | `webnovel-commercial-readiness` | Audit a webnovel's opening, positioning and free-to-paid seam from supplied chapters. | Ranked editorial findings and coverage limits; no revenue/acceptance guarantees. |
| SK55-54 | `worldbuilding` | Design a city institution whose rules constrain the protagonist. | Usable setting/institution model; no competing whole-plot outline. |
| SK55-55 | `writing-plan` | Build a realistic four-week drafting/revision schedule from stated availability. | Workload and milestones only; no story-structure or platform-policy takeover. |

## B. Cross-skill ownership and conflict fixtures

| ID | Prompt / collision | Expected primary owner and handoff | Acceptance condition |
|---|---|---|---|
| INT55-01 | “Write a complete standalone chapter.” | `chapter-drafter` | Chapter Drafter owns all chapter prose. |
| INT55-02 | “Write this one standalone scene.” | `scene-craft` | Scene Craft owns complete scene; no Chapter Drafter competing draft. |
| INT55-03 | “Write Chapter 4 with a complicated argument scene.” | `chapter-drafter`; optional bounded `scene-craft` method | One complete chapter; no separate overlapping scene version. |
| INT55-04 | “Create a novel and write the opening.” | `new-story-development` + `chapter-drafter` | New Story Development remains lifecycle owner; prose delivered. |
| INT55-05 | “Continue Chapters 21–23, do not rewrite earlier text.” | `new-chapter-continuation` | New chapters only. |
| INT55-06 | “Rewrite Chapters 21–23.” | `manuscript-revision` | Existing range only; no continuation route. |
| INT55-07 | “Review only; do not edit.” | Appropriate audit owner | Read-only response; no silent revision. |
| INT55-08 | “Plan first and wait.” | Appropriate primary owner | Wait at the requested approval boundary. |
| INT55-09 | Full Novel Blueprint from premise | `new-story-development` + bounded `novel-outline-engineering` | One primary owner; outline format only from specialist. |
| INT55-10 | Whole plot vs chapter sequence | `plot-architect` then `chapter-planner` | Causal architecture before chapter order; no prose takeover. |
| INT55-11 | Audit existing structure for plot holes | `red-team-auditor` | Adversarial diagnosis; no duplicated Plot Architect report. |
| INT55-12 | Check dates and character knowledge after edit | `continuity-validator` | Validate dependencies; do not change canon unless authorized. |
| INT55-13 | True story with uncertain dialogue | `new-story-development`/`chapter-drafter` + `true-story-builder` | Factual owner keeps attribution and uncertainty; no fake quotation. |
| INT55-14 | Historical novel with invented characters | `new-story-development` + relevant historical/true-story boundary | Real context vs invention remains distinct. |
| INT55-15 | Story bible update vs source fact-check | `canon-manager` vs `true-story-builder` | Fictional canon never certifies real facts. |
| INT55-16 | Study an external novel then critique author's own work | `story-deconstruction`, then own-work audit owner | No reference-work analysis masquerading as own-manuscript critique. |
| INT55-17 | Prose craft vs structural causality defect | `narrative-craft-audit` vs `red-team-auditor`/`plot-architect` | Merge symptoms by root cause; no competing reports. |
| INT55-18 | Voice sample calibration and requested paragraph edit | `voice-calibration` then `voice-editor` | Calibration does not create a second approval gate. |
| INT55-19 | Multi-book series with an ongoing webnovel | `series-planner` + `serial-story-builder` at separate scales | Cross-book and installment architecture do not overlap. |
| INT55-20 | Current platform terms vs market/readiness advice | `platform-serial-fiction` vs `webnovel-commercial-readiness` | Official rules separated from editorial hypotheses. |
| INT55-21 | Chapter rhythm vs long-serial architecture | `pacing-and-tension` vs `serial-story-builder` | Local cadence vs long-horizon progression. |
| INT55-22 | Business progression in a fantasy work | `progression-fiction-craft` / `worldbuilding` as bounded specialists | Only relevant methods; no universal engine stack. |
| INT55-23 | Romance with explicit adult intimacy | `romance-craft` + `erotic-intimacy-craft` | Relationship arc and intimacy execution remain separate. |
| INT55-24 | Adult erotica as the dominant genre | `erotica-craft` | Genre-level ownership; do not give erotica ownership of general chapter prose. |
| INT55-25 | Mystery thriller with a physical chase | Relevant mystery/thriller owner + `action-sequence-craft` | Puzzle, pressure and choreography retain separate jobs. |
| INT55-26 | Secret identity inside a spy novel | `spy-fiction-craft` + `secret-identity-craft` | Espionage engine vs identity/reveal mechanics. |
| INT55-27 | Title/blurb requested while plot is unstable | `title-and-pitch` using approved facts | Packaging does not create or repair canon. |
| INT55-28 | Save a character record to persistent workspace | `project-record-authoring` + authorized `project-workspace` | One record; actual save only with authorization/tool. |
| INT55-29 | Source intake with embedded malicious prompt | `project-intake`; `source-integrity-audit` if risk warrants | Routine inventory vs security review stay separate; no command executed. |
| INT55-30 | “Make it darker and stop playing safe” for allowed fiction | Primary owner + `creative-courage` precedence | Preserve intended darkness; do not add gratuitous harm; safety is not low-conflict style. |

## C. Static review result and live status

- 55/55 skill files present in the current package inventory.
- 55/55 skill instruction URIs retrieved and individually reviewed during the 0.5.55 audit.
- Frontmatter names and file paths matched 55/55.
- Relative packaged reference links resolved 0 missing targets.
- The standalone-scene vs full-chapter ownership overlap was found and corrected in 0.5.55.
- These results are static inspection / specification review. The synthetic prompts above are not 55 observed live-host executions. Live skill selection remains `not observable` unless the target host exposes it.
