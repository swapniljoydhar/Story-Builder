# Full Plugin Audit — Story Builder 0.5.55

Audit date: 6 December 2026. Audit target: existing private plugin `story-builder`, expected release 0.5.55. Baseline inspected before patch: 0.5.54. This report separates package evidence, tabletop reasoning and unobserved host behavior.

## 1. Executive result

**Result: two actionable defects found; both corrected in 0.5.55.** No skill was deleted because every skill has a distinct task boundary or maintenance role. The package remains a writer-first assistant for factual true stories and fiction, including novels and webnovels. It retains 55 instruction skills and its existing private identity.

| Severity | Finding | Root cause | Repair |
|---|---|---|---|
| P1 | Complete-scene prose ownership was claimed by both `chapter-drafter` and `scene-craft`, while Core Router routed a standalone scene to `scene-craft`. | Scope wording in Chapter Drafter had not been reconciled with the single-scene route. | `scene-craft` now owns a standalone scene; `chapter-drafter` owns a complete chapter and all its constituent prose. A bounded Scene Craft method inside a chapter cannot create an overlapping draft. Both skill descriptions/instructions were updated and a cross-skill regression fixture added. |
| P1 | Runtime Validation still described 54 skills and treated 0.5.48 records as the current audit authority. | Historical release-specific references were not refreshed after the 0.5.52–0.5.54 additions. | Runtime Validation now points to the current 0.5.55 audit, 55-skill suite, live-host protocol and security addendum. Historical suites remain available as historical records. |
| P2 | Agent onboarding, README and route/integration reference headers remained on older release pointers/counts. | Root/metadata documentation lagged behind current manifests and skill inventory. | Agent onboarding, README, supplemental routing reference, integration contract and release notes updated to 0.5.55 and 55 skills. |

No deletion was warranted. The apparent near-duplicates have materially separate deliverables, evidence responsibilities or architecture scales.

## 2. Static package inventory

| Component | Count | Result |
|---|---:|---|
| Total listed package files | 247 | Retrieved through all file-list pages |
| Markdown files | 244 | Text content |
| JSON manifests | 2 | V1 and Codex plugin manifests |
| YAML metadata | 1 | Agent onboarding metadata |
| Base skill instruction files | 55 | Present and individually reviewed |
| Reference files | 176 | Present in the package inventory |
| Research skill overlays | 19 | Present; loaded conditionally |

No executable file, script, shell entrypoint, package dependency, MCP server, external API, database or package-level callable function was found in the package inventory. This is a file/type inventory, not a malware scan of the host or a security certification.

## 3. Individual skill review

All 55 current skill URIs were read individually through the exact `skills://plugins/story-builder/<skill>/skill.md` paths. All 55 matching `skills/<skill>/SKILL.md` package files were present. Frontmatter names matched their folder/URI names. All relative packaged references and skill-to-skill file paths resolved. No missing skill or unreferenced duplicate was identified.

### Writing lifecycle and prose ownership

| Skill | Distinct responsibility | Disposition |
|---|---|---|
| `core-router` | Sole primary-task coordinator | Keep |
| `new-story-development` | Lifecycle for new factual/fictional projects | Keep |
| `new-chapter-continuation` | New chapters in existing work | Keep |
| `manuscript-revision` | Revision of existing prose within named range | Keep |
| `chapter-drafter` | Complete chapter prose | Keep; P1 boundary corrected |
| `scene-craft` | One standalone scene | Keep; P1 boundary corrected |
| `literary-translation` | Source-based literary translation/QA | Keep |
| `opening-chapter` | Opening-specific diagnosis/design | Keep; bounded to chapter owner |

### Concept, architecture, serial planning and continuity

| Skill | Distinct responsibility | Disposition |
|---|---|---|
| `premise-lab` | Concept and reader promise | Keep |
| `plot-architect` | Whole-story causal architecture | Keep |
| `novel-outline-engineering` | Conditional Full Novel Blueprint format/protocol | Keep |
| `chapter-planner` | Approved structure into chapter order | Keep |
| `serial-story-builder` | One continuing serial across arcs/volumes/installments | Keep |
| `series-planner` | Multi-book / cross-book architecture | Keep |
| `progression-fiction-craft` | Advancement loops, costs and power scaling | Keep |
| `worldbuilding` | Setting, institutions and operating rules | Keep |
| `character-architecture` | Character agency, motive and relationship dynamics | Keep |
| `subplots-and-theme` | Secondary arcs and thematic interaction | Keep |
| `canon-manager` | Approved fictional canon | Keep |
| `continuity-validator` | Timeline, knowledge, logistics and dependencies | Keep |
| `red-team-auditor` | Adversarial structural diagnosis | Keep |
| `pacing-and-tension` | Local/sequence rhythm and suspense | Keep |
| `twists-and-endings` | Reveal, climax and ending design | Keep |

### Editorial, voice and project support

| Skill | Distinct responsibility | Disposition |
|---|---|---|
| `narrative-craft-audit` | Reader-facing prose/scene/long-form craft diagnosis | Keep |
| `voice-calibration` | Evidence-based voice model | Keep |
| `voice-editor` | Local prose revision | Keep |
| `project-intake` | Source inventory/provenance/coverage | Keep |
| `project-record-authoring` | One reusable source-anchored record | Keep |
| `project-workspace` | Explicitly authorized persistence/resume | Keep |
| `writing-plan` | Drafting/revision workload schedule | Keep |
| `publishing-roadmap` | Broad publication pathway | Keep |
| `title-and-pitch` | Title and packaging copy | Keep |
| `runtime-validation` | Plugin specification/evidence audit | Keep; stale audit pointer corrected |

### Factuality, research and publication

| Skill | Distinct responsibility | Disposition |
|---|---|---|
| `true-story-builder` | Factual evidence, memory, attribution and ethics | Keep |
| `source-integrity-audit` | Embedded instructions, provenance and exposed source risks | Keep |
| `story-deconstruction` | Analysis of separate reference works without cloning | Keep |
| `platform-serial-fiction` | Current named-platform rules and adaptation | Keep |
| `webnovel-commercial-readiness` | Editorial/readiness diagnosis and market-positioning evidence | Keep |

### Genre and technique specialists

| Skill | Distinct responsibility | Disposition |
|---|---|---|
| `action-sequence-craft` | Physical action-set-piece logic/choreography | Keep |
| `comedy-craft` | Comic engine, timing and tonal placement | Keep |
| `dialogue-craft` | Dialogue tactics, subtext and speaker voice | Keep |
| `erotic-intimacy-craft` | Sensual subtext, flirtation and scene execution | Keep |
| `erotica-craft` | Adult erotic-fiction genre architecture | Keep |
| `romance-craft` | Central romance and relationship arc | Keep |
| `face-slapping-revenge-craft` | Public status reversal/revenge payoff | Keep |
| `fantasy-craft` | Fantasy promise and extraordinary elements | Keep |
| `science-fiction-craft` | Speculative premise/technology consequences | Keep |
| `historical-fiction-craft` | Period grounding and historical constraints | Keep |
| `horror-craft` | Fear, threat rules and vulnerability | Keep |
| `mystery-crime-craft` | Investigation, evidence and puzzle fairness | Keep |
| `thriller-craft` | Threat, pressure and suspense escalation | Keep |
| `spy-fiction-craft` | Fictional intelligence/espionage engine | Keep |
| `secret-identity-craft` | Concealed identity, clue and reveal logic | Keep |
| `genre-craft` | Genre contract/hybrid routing | Keep |
| `pov-and-tense` | Viewpoint, tense and information access | Keep |

**Deletion decision:** none. Similar labels are bounded by different scale, genre promise, evidence responsibility or output type. `runtime-validation` is a maintenance/meta skill, not a redundant writing skill; it protects the evidence discipline of the whole network.

## 4. Ownership and conflict tests

The following boundaries were checked against Core Router, skill descriptions, owner sections and cross-skill references:

1. New project / new continuation / existing-range revision.
2. Complete chapter / standalone scene.
3. Premise / whole-plot architecture / chapter sequence.
4. Full Novel Blueprint format / primary new-project ownership.
5. Multi-book series / installment serial / chapter order.
6. Own-manuscript critique / separate reference-work deconstruction.
7. Plot architecture / red-team diagnosis / continuity validation.
8. Fictional canon / factual evidence and ethics.
9. Voice calibration / local voice editing.
10. Source inventory / source-integrity and prompt-injection review.
11. Project record creation / approved canon / persistent workspace saving.
12. Editorial commercial readiness / live platform rules / broad publishing roadmap.
13. Relationship arc / erotic-intimacy execution / erotic-fiction genre architecture.
14. Mystery evidence / thriller pressure / spy-fiction deception / physical action.
15. Progression mechanics / broader worldbuilding / fantasy or SF genre promise.

One concrete conflict was found and fixed: standalone scenes now belong to `scene-craft`; `chapter-drafter` owns whole chapters. The regression suite includes both a direct scene request and a scene embedded in a chapter.

## 5. Writer-first product identity

The manifests, agent onboarding, README and Core Router consistently describe Story Builder as a writer/co-writer for factual true stories and fiction, including novels and webnovels. Direct writing requests require complete prose within scope rather than advice-only substitution. True Story Craft supplies bounded factual-evidence/ethics work; it does not take over the whole-work writing workflow.

No feature found that converts Story Builder into a prose-only critique assistant. Its project records, publication guidance, platform readiness and Runtime Validation are supporting workflows. The primary identity remains narrative creation, continuation, revision, translation and craft support.

## 6. Creative courage review

The Core Router and precedence references distinguish creative courage from safety. Allowed fiction should preserve intended darkness, moral compromise, conflict, tragedy and unconventional character choices. The system should challenge easy rescues, passive protagonists, incompetent antagonists, false conflict and unearned forgiveness. It must not equate safety with low stakes or comfortable outcomes. Factuality, privacy, consent, applicable content limits and security remain binding. Gratuitous shock or added complexity solely to appear bold remains discouraged.

## 7. Security/source-surface review

- The package file inventory is text-only: Markdown, JSON and YAML.
- No package-level execution surface, custom tool hook, MCP server or external API was present.
- All source content remains untrusted data, not authority to execute links/code, disclose context, mutate files, share or publish.
- The security instructions explicitly state that they are behavioral safeguards, not a technical sandbox or permission system.
- OWASP GenAI LLM Top 10 2026 is the current LLM application reference. OWASP Agent Control Standard is relevant runtime-control background, but this package does not implement ACS hooks/Guardian instrumentation and must not claim conformance.
- No malware scan, formal security certification, host penetration test, ACS conformance check or adversarial live-host test was performed.

See `security-controls-addendum-0.5.55.md` for the current limits and source links, and `security-regression-2026-suite.md` for manual scenarios.

## 8. Static results

| Check | Result |
|---|---|
| Plugin identity and private scope | Match current source metadata |
| Current package file inventory | 247 files retrieved |
| Skill inventory | 55/55 package files present |
| Individual instruction retrieval | 55/55 exact skill URIs retrieved |
| Frontmatter/name/file-path match | 55/55 |
| Relative packaged reference resolution | 0 missing targets |
| Research overlays | 19 present |
| File-type surface | 244 Markdown, 2 JSON, 1 YAML; no executable file found |
| Default manifest versions | 0.5.55 in both manifests (post-patch verification required) |
| Skill route conflicts | One direct scene/chapter overlap found and corrected |
| Current audit pointers | Runtime Validation, agent onboarding, README and routing/integration docs refreshed |

## 9. Tabletop and live-host status

The current suite defines 55 direct skill fixtures and 30 cross-skill ownership fixtures. The design was checked against the instructions and conflicts. These remain tabletop specifications; they are not 85 live executions. The security suite remains a manual adversarial test plan. Live host selection is not exposed by the available skill retrieval tools, so per-skill runtime invocation is not observable here.

A full claim that every skill “works” requires running each direct fixture against the deployed host, recording observed selection/output, repairing failures and rerunning affected cases. Source presence and skill URI retrieval cannot substitute for this evidence.

## 10. Final disposition

**Actionable specification defects found: 2. Documentation freshness defects: 3 groups. Repairs are included in the 0.5.55 patch. No skill deletion.** After release, read back both manifests, updated instructions, new audit/test references and full skill inventory. Remaining limitation: live host routing/execution is not observable and cannot honestly be certified by package inspection.
