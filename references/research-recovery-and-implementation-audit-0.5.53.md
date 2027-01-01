# Research recovery, source-coverage and implementation audit

**Plugin release:** 0.5.53
**Sources audited:** `Rewrite_Clan_Novel_Complete.json`, `Pasted text(7).txt`, the recovered-context note for `Rewrite Clan Novel (1)`, and the existing Story Builder 0.5.52 source package.
**Purpose:** make clear what was actually recovered, where every supported research stage is used in Story Builder, what remains missing, and what was added in 0.5.53. This is a research-provenance and implementation record, not story canon.

## 1. Executive result

The source files support a substantial comparative research corpus, but they do **not** contain reports labelled Part XI or Part XII. The JSON's current active chain contains the main research through Part IX and a final, unlabelled finale-design report. The recovered-context inventory identifies that unlabelled report as the Part X finale-architecture material. `Pasted text(7).txt` contains the separately labelled Part XIII finale-calibration report and later Story Builder implementation discussion.

A complete branch audit of the JSON did not reveal the missing two reports. It contains 156 mapping nodes: 135 nodes on the current active parent chain and 21 off-path nodes. The off-path nodes include an alternate full Part IV comparative report and short ending observations, now preserved separately in Appendix C of `rewrite-clan-research-source-archive-2026-12-06.md`. They do not contain Parts XI or XII.

The Library's recovered-context note says the separate conversation `Rewrite Clan Novel (1)` contained 11 nodes, repeated the earlier finale report and linked to a separate shared conversation. The linked share could not be retrieved through the available route. This does not establish that the missing reports never existed; it establishes that they are not recoverable from the supplied JSON, pasted text and accessible companion record in this audit.

Story Builder 0.5.52 already carried the main reusable long-form craft synthesis and 15 skill overlays. Release 0.5.53 closes several practical routing gaps, preserves substantive off-path evidence, adds an author-facing end-to-end novel-making guide and records the source/recovery audit. It does **not** fabricate Parts XI/XII or claim live execution of tabletop tests.

## 2. Source inventory and extraction method

### 2.1 `Rewrite_Clan_Novel_Complete.json`

- Parsed as UTF-8 with BOM (`utf-8-sig`).
- Root conversation mapping: 156 nodes.
- Active parent chain from the export's current node: 135 nodes.
- Nodes outside that active chain: 21.
- Node roles in the complete mapping: 144 assistant, 11 user and 1 without a role.
- Content includes user-visible text, internal thought records and reasoning-recap records. Node count is not the number of user-visible research messages.
- Ten long final assistant research reports were identified in the active chain and preserved in the source archive. Shorter ordinary messages were not treated as separate research reports.
- Six substantive text messages in off-path branches were found and preserved separately in Appendix C: the alternate user request, three short progress/ending observations and an alternate Part IV report. This branch appendix does not alter the main sequence.
- No JSON text, attachment metadata or recoverable node in the mapping contained a missing Part XI or Part XII research report.

### 2.2 `Pasted text(7).txt`

- 612 lines and approximately 40.5K characters.
- Begins with the request to continue into finale calibration.
- Contains the explicitly labelled Part XIII finale-calibration report, then a collective research verdict, the earlier Story Builder 0.5.49 implementation discussion and the correction that the initial implementation had not incorporated all the research.
- No Part XI or Part XII research report appears in this file.
- The full supplied text remains preserved in Appendix A of the source archive.

### 2.3 Companion recovery record and inaccessible share

The Library's `rewrite_clan_novel_recovered_context.md` records the separate `Rewrite Clan Novel (1)` conversation as 11 stored nodes. It says that conversation repeated the previous finale report, then contained a link to a further shared conversation whose contents could not be retrieved. No claim is made about the contents of that unavailable share.

### 2.4 Similar headings in the separate Dad System outline

A separate Library artifact named `Dad_System_My_Beast_Shop_Is_Raising_a_Clan_V4.6.4_Whole_Plot_Stress_Test_Master.md` and its V4.6.5 counterpart contain headings called **Part XI — Opening and Production Tests** and **Part XII — The 13-Arc Master Map**. Those are story-outline sections for that specific Dad System project, not the missing research reports in `Rewrite_Clan_Novel_Complete.json` or `Pasted text(7).txt`. They must not be relabelled as Parts XI/XII of the comparative research or treated as universal writing rules. Their story-specific checks can be consulted when the user later asks Story Builder to work on that project.

## 3. Recovered research sequence and operational destination

| Research stage | What the recovered report contributes | Story Builder implementation destination |
|---|---|---|
| **Part I: contest, submissions and uploaded manuscripts** | Contest framing; three Inkstone editorial articles; five WebNovel contest submissions; four uploaded WTR manuscripts; opening/reader-promise evidence; limits on interpreting public collections and rankings | `opening-chapter`, `new-story-development`, `story-deconstruction`, `platform-serial-fiction`, `webnovel-commercial-readiness`; now routed through new 0.5.53 overlays. Platform rules must be rechecked live for a current decision. |
| **Part II: engines after the opening hook** | How family, clan, System, beast and commercial activity create renewable situations; how the engines and relationships affect each other | Long-form framework Sections 1–3, 5–6; overlays for `new-story-development`, `plot-architect`, `progression-fiction-craft` and `serial-story-builder` |
| **Part III: mid-to-late story analysis** | Comparative examination of the four uploaded works beyond their openings; what sustains or weakens development, repeated patterns and payoff | `story-deconstruction`, `red-team-auditor`, `pacing-and-tension`; framework engine and serial sections |
| **Part IV: comparative research of additional works** | Ten further comparisons across WTR and WebNovel; differing engine designs, expansion paths, ending patterns and failure risks | `story-deconstruction`; full alternate branch report retained separately in archive Appendix C |
| **Part V: durable engine craft** | Relationship and family continuity, supporting cast, power growth, action, business and institutional operations, limits and failure modes | Framework Sections 2–8; `character-architecture`, `worldbuilding`, `progression-fiction-craft`, `plot-architect` |
| **Part VI: 200–500-chapter serial architecture** | Sustainable long-range development, changing engine roles, continuity, scale management and repetition risks | `serial-story-builder`, `chapter-planner`, `new-chapter-continuation`; optional chapter-range lenses, never quotas |
| **Part VII: living cast and intelligent antagonists** | Independent secondary-character goals, obligations, resources and development; adaptive opposition; non-combat conflict | `character-architecture`, `plot-architect`, `red-team-auditor`; framework Sections 7–8 |
| **Part VIII: chapter-by-chapter reader experience** | Scene/chapter/mini-arc/major-arc rewards, ending variety, rhythm and “repetition with difference” | `chapter-planner`, `pacing-and-tension`, `serial-story-builder`; framework Section 9 |
| **Part IX: reader journey Chapter 1–500** | Early promise clarity; middle-stage maturation; late-stage preservation of the original reader contract; reader orientation and memory | `new-story-development`, `opening-chapter`, `serial-story-builder`, `webnovel-commercial-readiness`, `continuity-validator`; new 0.5.53 overlays improve direct routing |
| **Part X: finale architecture material** | The final JSON report is unlabelled in the raw active chain; the companion recovery inventory identifies it as Part X. It discusses promise → progress → payoff, convergence, consequences, aftermath and the stopping point | Framework Section 11; `twists-and-endings`, `red-team-auditor`, `continuity-validator` |
| **Part XI** | **Not recovered.** No corresponding research report appears in the supplied JSON, including its off-path nodes, or in `Pasted text(7).txt`. | No content is invented or routed as recovered research. |
| **Part XII** | **Not recovered.** Same evidentiary status as Part XI. The similarly numbered sections in the Dad System outline are a different artifact. | No content is invented or routed as recovered research. |
| **Part XIII: finale calibration** | Comparative closing-arc assessment of four completed uploaded manuscripts; ongoing `Last Patriarch` excluded from finale scoring; distinguishes completed finale, open-but-complete ending and volume transition; calibrates the 10-point finale subrubric | Framework Section 11; `twists-and-endings`, `red-team-auditor`, `continuity-validator`; finale score is endpoint-specific |

## 4. What is already implemented from 0.5.52

The 0.5.52 release added:

- A reusable framework for six *candidate* engines: family/relationships, clan/institution, System/progression, beast/companion, commerce/operations and external opposition. Only engines supported by the reader promise are used.
- Progression as changed capability, option, authority, obligation, cost, vulnerability or relationship state, rather than raw numerical accumulation.
- Conditional family lifecycle and pregnancy/parenthood treatment that preserves agency, care work, recovery, practical constraints and the children's individuality where relevant.
- Institutional capability and independence checks; companion autonomy; viable business/service loops; supporting-character agency; adaptive antagonists.
- Nested scene, chapter, mini-arc, major-arc and whole-serial rewards; repetition-with-difference; opening/middle/late reader-promise checks.
- Plot completion and life-state completion for endings, the flexible six-stage finale architecture and the calibrated 10-point finale subrubric.
- A comparative-study method that transfers abstract craft functions rather than copying distinctive characters, dialogue, scenes, systems, twists or event chains.
- Fifteen workflow overlays and a routing map, plus 38 written tabletop acceptance scenarios.

The 45/30/15/10 total evaluation weighting remains provisional and not statistically validated. The 38 acceptance scenarios are specifications, not completed live-host tests. Existing 55 base skills were retained; the overlays supplement them rather than replacing their skill instructions.

## 5. What 0.5.53 adds

### 5.1 Source and implementation transparency

- This audit gives each recovered stage a documented workflow destination.
- Substantive off-path text is now preserved in source archive Appendix C with node IDs and provenance.
- The raw unlabelled final JSON block is not falsely relabelled; the separate recovered-context inventory's Part X description is recorded as the basis for the identification.
- The XI/XII absence and the unrelated Dad System outline heading collision are explicit.

### 5.2 Practical novel-making journey

`research-informed-novel-making-journey-2026-12-06.md` gives authors a usable route from intake and reader promise through engine design, cast, world/institutions, macro-causality, serial arcs, chapter planning, drafting, continuity, revision, finale and optional publication readiness. It offers three working modes (project-building, writing and review) and a repeatable chapter cycle. The route is adaptable: it does not force a full blueprint on a chapter request or require an author to finish every planning document before drafting.

### 5.3 Four additional skill overlays

Four 0.5.53 overlays now provide explicit integration for:
- `opening-chapter`: clear promise and premise demonstration without a mandatory “Golden Three” formula;
- `platform-serial-fiction`: historical contest/editorial research kept separate from current official requirements and contract terms;
- `webnovel-commercial-readiness`: reader promise, early serial evidence and commercial-signal limits without claiming measured retention;
- `continuity-validator`: arc-to-arc state inheritance for characters, relationships, institutions, resources, knowledge and unresolved threads.

The routing map now points to 19 overlays total. Base skill ownership remains unchanged.

## 6. Evidence boundaries and reliability notes

- The research session's own notes say that not all reference novels were read line by line from beginning to end at every stage. Some analyses used targeted openings, later samples, chapter navigation, prior notes or ending lead-ins. The source archive preserves the qualifications where available.
- WTR texts were translated; chapter numbering and titles can differ, and some pages were incomplete or blocked. Broad structural observations are more reliable than fine-grained claims about original wording or authorial intent.
- The WPC showcase and public collection counts are discovery/interest signals. They do not establish reader retention, completion, paid conversion, author revenue or the causal reason a work succeeded.
- Official platform/contest rules are time-sensitive. Historical findings in Part I are not current terms. Use `platform-serial-fiction` and verify the applicable official sources again before a real submission, contract, AI-policy, length or monetisation decision.
- `Last Patriarch` is described as ongoing in the research context, so it is not a completed-finale comparator. `The Stronger My Pet...` is treated as a volume transition at the inspected endpoint, not a completed series finale.
- An outline can support architecture analysis, not proof of prose quality. A sample cannot prove whole-book execution. A complete ending sample supports a finale assessment only for that endpoint and inspected source.
- The archive's prior-session citation tokens are historical transcript artefacts, not live citations. Preserved URLs may be reopened when a fresh research task requires verification.

## 7. How Story Builder should use the material

1. The **Core Router** remains the only coordinator. It chooses the primary workflow based on the author's actual request.
2. Load the novel-making journey when the author asks how to build, organise or resume a whole novel project; do not dump it into every ordinary chapter response.
3. Load the long-form craft framework only when the promise or task warrants it. Treat the six engines as candidates, not a required stack.
4. Load only the overlays relevant to the active task. The routing map is an index, not an instruction to load all 19 overlays.
5. Keep independent reference research separate from a user's own canon until the user authorises adaptation. Any application begins as a proposal.
6. For an existing manuscript, establish source authority and current draft state before recommending structural changes.
7. After an approved material change, use continuity checks proportionate to its direct and indirect dependencies.
8. Verify current platform rules live whenever current platform compliance or commercial terms materially affect the answer.
9. State the exact source and manuscript coverage. Never claim that inaccessible or missing material was read.

## 8. Validation status

- Source mapping: completed by inspecting the JSON mapping, active parent chain and substantive off-path user-visible text nodes.
- Pasted continuation: inspected as a complete 612-line text file.
- Companion record: inspected for the second conversation and inaccessible share limitation.
- Plugin package: 0.5.52 source inspected before creating this overlay update.
- New manifests and documentation: static validation is performed during release construction and after publication read-back.
- Acceptance suite in this release: tabletop specifications only. They are not automatically run by the plugin and are not evidence of live routing.
- Live-host routing across all 55 skills: not claimed.

**Final recovery verdict:** The available materials contain research through Part IX, the finale-architecture block identified by the companion recovery record as Part X, and Part XIII finale calibration. Parts XI and XII remain missing. The useful research that *is* present is now mapped to Story Builder's core framework and 19 relevant skill overlays without inventing the missing reports or converting comparative findings into a user's canon.
