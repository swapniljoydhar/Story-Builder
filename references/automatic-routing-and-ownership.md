# Automatic Routing and Skill Ownership — Current for Story Builder 0.8.1

Core Router is the sole **routing authority**, not the integration coordinator. It classifies the request and selects exactly one primary execution owner, then stops. The selected owner controls source inspection, conditional specialist selection, handoffs, integration, proportionate validation and delivery. Use this map with `../skills/core-router/SKILL.md`; it does not override the operation-precedence rules there. Host selection remains host-controlled.

## Project and prose owners

| Request | Primary owner | Boundary |
|---|---|---|
| New narrative project lifecycle | `new-story-development` | Specialists contribute bounded methods; owner integrates and delivers. |
| Premise only | `premise-lab` | Not a full lifecycle. |
| Construct/repair plot architecture | `plot-architect` | Not read-only diagnosis. |
| Read-only structural audit | `red-team-auditor` | No silent repair. |
| Approved structure to chapter sequence | `chapter-planner` | No prose drafting. |
| New webnovel arc/installment architecture | `serial-story-builder` | Not cross-book series design. |
| Multiple-book series plan | `series-planner` | Book scale, not installment scale. |
| Full blueprint for new project | `new-story-development` | `novel-outline-engineering` owns the blueprint-format contribution. |
| Reusable outline template only | `novel-outline-engineering` | Format artifact only. |
| New consecutive chapters in existing work | `new-chapter-continuation` | New prose only; owner controls optional specialist support and integration. |
| One isolated complete chapter | `chapter-drafter` | Approved/adequate brief; owns complete chapter prose. |
| Rewrite existing chapter range | `manuscript-revision` | Exact authorized range. |
| Small passage/line edit | `voice-editor` | No chapter-range workflow. |
| One standalone scene | `scene-craft` | Complete scene only. |
| Opening line/page/prologue diagnosis | `opening-chapter` | `chapter-drafter` owns complete chapter prose. |
| Focused prose/reader-experience audit | `narrative-craft-audit` | Diagnosis, not default rewrite. |
| Integrated quality assessment | `novel-production-qa` | Multiple quality dimensions at chapter/arc/novel scope; owner integrates bounded findings. |
| Continuity only | `continuity-validator` | Checks established facts and dependencies; no silent rewrite. |

## Focused specialist owners

| Standalone deliverable | Primary owner |
|---|---|
| Character profiles, motivation, agency, arcs | `character-architecture` |
| World, politics, culture, magic, technology | `worldbuilding` |
| Genre selection/blending/conventions | `genre-craft` |
| Romance/relationship arc | `romance-craft` |
| Twist/reveal/climax/ending | `twists-and-endings` |
| Dialogue/subtext/banter | `dialogue-craft` |
| Pacing/tension/escalation | `pacing-and-tension` |
| Subplots/themes/motifs | `subplots-and-theme` |
| Physical action set piece | `action-sequence-craft` |
| Comedy/satire | `comedy-craft` |
| Fantasy, historical fiction, horror, mystery/crime, science fiction, progression fiction, spy fiction or thriller craft | Corresponding craft skill |
| Secret identity/double life | `secret-identity-craft` |
| Face-slapping/status reversal | `face-slapping-revenge-craft` |
| Adult sensuality/intimacy subtext | `erotic-intimacy-craft` |
| Adult erotica as central genre | `erotica-craft` |
| Reference narrative analysis | `story-deconstruction` |

## Factual, project and publishing owners

| Request | Primary owner | Bounded support / boundary |
|---|---|---|
| Develop a new factual narrative, memoir, biography or oral history | `new-story-development` | `true-story-builder` contributes bounded factuality and ethics checks. |
| Focused evidence/memory/sourcing/attribution/ethics audit only | `true-story-builder` | Not the end-to-end project, continuation or prose-revision owner. |
| Literary translation | `literary-translation` | Supplied source text remains authoritative. |
| Title/logline/synopsis/blurb/pitch/query | `title-and-pitch` | Packaging, not plot redesign. |
| Named publishing platform rules | `platform-serial-fiction` | Verify current rules when material. |
| Webnovel commercial/editorial readiness | `webnovel-commercial-readiness` | Readiness assessment, not a guarantee. |
| Writing/revision schedule | `writing-plan` | Fit the plan to stated goals. |
| Draft-to-publication plan | `publishing-roadmap` | Verify current submission rules when relevant. |
| Source inventory/version authority | `project-intake` | Inventory and source coverage. |
| Canon/timeline/character-knowledge ledger | `canon-manager` | Approved fictional state and traceability. |
| One reusable source-anchored record | `project-record-authoring` | No automatic database. |
| Initialize/resume/update persistent workspace | `project-workspace` | User-authorized file-based persistence. |
| File/source/hidden-text integrity audit | `source-integrity-audit` | Integrity inspection, not routine inventory. |
| Plugin package/host behavior audit | `runtime-validation` | Separates static, retrieval, selection and execution evidence. |
| POV/tense selection or repair | `pov-and-tense` | Viewpoint, tense and information limits. |
| Voice model from samples | `voice-calibration` | Evidence-based voice profile. |

## Selection and orchestration rule

A specialist owns the request when the deliverable is entirely within that specialist's bounded remit and no higher-precedence project/operation owner applies. When the same specialist topic is one component of a new project, existing-manuscript continuation/revision, isolated chapter, or integrated QA, the corresponding project/operation owner remains primary and the specialist contributes only a bounded return.

Core Router does **not** choose the supporting roster. After inheriting the route, the primary owner inspects the actual task and sources, then chooses the smallest sufficient specialist set. A specialist is activated only when it addresses a concrete dependency, adds a distinct method/check/decision, and can return a bounded contribution. Specialists do not recursively delegate, create competing plans/drafts, or silently modify canon. The owner resolves overlap and disagreements, chooses proportionate validation, integrates the work and delivers one result. See `skill-integration-contract-0.8.0.md`.

Use `conditional-workflow-loading.md` to choose context depth. A route table or correct-looking artifact is not proof that the host selected or retrieved a skill. The host controls actual discovery, retrieval and activation.

## Factual narrative ownership

A new memoir, biography, oral history or evidence-grounded narrative is a new-project lifecycle and belongs to `new-story-development`. For new consecutive chapters in an existing factual manuscript, use `new-chapter-continuation`; for changes to already-written chapters, use `manuscript-revision`. `true-story-builder` supports these workflows with evidence, memory, attribution and ethical-representation methods. It owns the deliverable only when the request is a focused factuality/ethics assessment rather than project development or prose production.
