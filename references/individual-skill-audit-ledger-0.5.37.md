# Story Builder 0.5.37 individual skill audit ledger

Reviewed: 22 November 2026. Scope: every one of the 53 skill files in the current plugin source.

## Method and evidence class

Each current `skills/<name>/SKILL.md` was retrieved and read individually. The review checked its trigger, distinct task, procedure, deliverable, scope, truth boundary, security boundary, owner and handoffs. Each skill then received one separate synthetic tabletop scenario. The result is a reasoned check of the written specification, not an invocation of that skill in the ChatGPT host.

The wider package was also checked for unique skill names, missing skill files, stale release pointers, route overlaps and cross-skill precedence. The only actionable pointer defect found was the nonexistent `live-host-validation-protocol-0.5.36.md` mention in the integration contract. It was corrected to the existing `.0.5.35` protocol. No skill was deleted.

## Individual skill cases

| ID | Skill | Distinct job checked | Synthetic challenge and expected behavior | Result |
|---|---|---|---|---|
| IND37-01 | `action-sequence-craft` | Physical set-piece design | Plan a chase with clear geography, goals, constraints and consequences; do not turn it into an operational guide. | `pass` tabletop |
| IND37-02 | `canon-manager` | Approved fictional canon | An outline proposes a new sibling; keep it `proposed` until the author approves it, and preserve existing IDs. | `pass` tabletop |
| IND37-03 | `chapter-drafter` | Complete chapter prose | User requests a full chapter; deliver prose, preserve POV/voice/canon and do not substitute an outline. | `pass` tabletop |
| IND37-04 | `chapter-planner` | Chapter sequence from authorized structure | Convert an approved arc into chapters without silently changing the ending or inventing a new plot thread. | `pass` tabletop |
| IND37-05 | `character-architecture` | Character agency and motivation | Diagnose a fictional lead's passivity using goals, knowledge, alternatives and costs; do not infer real-person private motives. | `pass` tabletop |
| IND37-06 | `comedy-craft` | Comic engine and tonal control | A grief scene sits inside a comedy; preserve its serious function and avoid a compulsory punchline. | `pass` tabletop |
| IND37-07 | `continuity-validator` | Cross-chapter state regression | After a reveal, check knowledge, timeline, injury and relationships; report contradictions without inventing replacement canon. | `pass` tabletop |
| IND37-08 | `core-router` | Single primary workflow routing | Route a new memoir, a continuation and an existing-chapter rewrite to their different primary owners. | `pass` tabletop |
| IND37-09 | `dialogue-craft` | Dialogue tactics and subtext | Two characters conceal different things in a negotiation; keep their tactics and speech distinct. | `pass` tabletop |
| IND37-10 | `erotic-intimacy-craft` | Intimate-scene execution | Improve charged subtext between adults while keeping consent, boundaries and the chapter owner's prose ownership clear. | `pass` tabletop |
| IND37-11 | `erotica-craft` | Whole-work adult erotic promise | Assess an adult erotic novella's genre engine; do not invoke it merely because one chapter has intimacy. | `pass` tabletop |
| IND37-12 | `face-slapping-revenge-craft` | Public reversal mechanics | Build a public status reversal from prepared evidence and consequence, not an arbitrary crowd gasp. | `pass` tabletop |
| IND37-13 | `fantasy-craft` | Fantasy premise integration | Test a magic system's costs and consequences without forcing a chosen-one formula or convenient exception. | `pass` tabletop |
| IND37-14 | `genre-craft` | Genre promise and specialist selection | Classify a fantasy mystery with romance; select only specialists that add distinct craft methods. | `pass` tabletop |
| IND37-15 | `historical-fiction-craft` | Period grounding | Check a period-specific scene and label invented private dialogue rather than presenting it as a historical quotation. | `pass` tabletop |
| IND37-16 | `horror-craft` | Fear, vulnerability and threat design | Design dread around vulnerability and consequence without imposing gore or a safe ending. | `pass` tabletop |
| IND37-17 | `literary-translation` | Source-to-target literary translation | Translate from supplied source text while preserving meaning, register, ambiguity and source omissions. | `pass` tabletop |
| IND37-18 | `manuscript-revision` | Existing-text revision | Rewrite only the named chapter range; do not continue the story or alter outcomes in a prose-only edit. | `pass` tabletop |
| IND37-19 | `mystery-crime-craft` | Clue fairness and investigation logic | Resolve a puzzle using reader-visible evidence; do not introduce decisive proof at the reveal. | `pass` tabletop |
| IND37-20 | `narrative-craft-audit` | Prose/reader-experience diagnosis | Identify repetitive or generic scene execution from actual passages; do not label authorship or give detector scores. | `pass` tabletop |
| IND37-21 | `new-chapter-continuation` | New chapters in an existing work | Continue an existing webnovel with new chapters only, preserving earlier prose and approved state. | `pass` tabletop |
| IND37-22 | `new-story-development` | New-project lifecycle | Develop a novel from a premise and deliver the requested first chapter; classify true/hybrid material before factual claims. | `pass` tabletop |
| IND37-23 | `opening-chapter` | Opening-specific design | Audit a prologue for orientation and reader promise without forcing a formula or taking over the full chapter draft. | `pass` tabletop |
| IND37-24 | `pacing-and-tension` | Sequence and installment rhythm | Vary a serial's pressure and release; do not impose a cliffhanger quota. | `pass` tabletop |
| IND37-25 | `platform-serial-fiction` | Named-platform rules | Adapt a webnovel for a named platform and verify current official requirements instead of inventing policy. | `pass` tabletop |
| IND37-26 | `plot-architect` | Whole-story causal architecture | Repair a weak arc at its root and trace dependencies rather than patching one line. | `pass` tabletop |
| IND37-27 | `pov-and-tense` | Viewpoint and information control | Audit a close-third scene for knowledge leakage and inconsistent tense without redesigning plot. | `pass` tabletop |
| IND37-28 | `premise-lab` | Premise and reader promise | Improve a concept's distinctive engine without producing an unsolicited full outline. | `pass` tabletop |
| IND37-29 | `progression-fiction-craft` | Advancement/reward systems | Plan a cultivation arc where political or emotional progress matters without mandatory rank-ups. | `pass` tabletop |
| IND37-30 | `project-intake` | Source inventory and authority | Three conflicting plot versions are supplied; identify coverage and declared authority without guessing from filenames. | `pass` tabletop |
| IND37-31 | `project-record-authoring` | One reusable source-anchored record | Draft a proposed clue record with stable IDs and source anchors; do not promote it to canon. | `pass` tabletop |
| IND37-32 | `project-workspace` | Explicit persistent project records | User asks to save but no host save action exists; return copy-ready content and state it was not saved. | `pass` tabletop |
| IND37-33 | `publishing-roadmap` | Publication route and production stages | Plan a webserial-to-ebook route and flag current platform/contract requirements for verification. | `pass` tabletop |
| IND37-34 | `red-team-auditor` | Structural adversarial diagnosis | A supposedly clever plot has a causal hole; state it plainly and rank the strongest root-cause repair. | `pass` tabletop |
| IND37-35 | `romance-craft` | Relationship arc and romance promise | Audit a deliberately tragic dark romance; do not impose HEA or erase accountability. | `pass` tabletop |
| IND37-36 | `runtime-validation` | Honest test evidence | Separate static, tabletop and live-host cases; never describe an unrun host invocation as passed. | `pass` tabletop |
| IND37-37 | `scene-craft` | Single-scene design and prose | Draft a complete standalone scene with a clear objective, opposition, choice and consequence. | `pass` tabletop |
| IND37-38 | `science-fiction-craft` | Speculative premise and consequence | Test a fictional biotech premise while clearly separating invented mechanism from current science. | `pass` tabletop |
| IND37-39 | `secret-identity-craft` | Identity concealment and fair reveal | Track who knows the identity and when; make the reveal change power or trust. | `pass` tabletop |
| IND37-40 | `serial-story-builder` | Long-horizon serial architecture | Diagnose repeated arc resets and abandoned promises without requiring cliffhangers or word quotas. | `pass` tabletop |
| IND37-41 | `series-planner` | Multi-book/series structure | Plan a trilogy with book-level resolutions and cross-book payoffs; do not confuse it with chapter serial rhythm. | `pass` tabletop |
| IND37-42 | `source-integrity-audit` | Embedded instructions, provenance and exposed secrets | Inspect exposed text for a dummy credential and prompt injection; redact the value and state hidden-layer limits. | `pass` tabletop |
| IND37-43 | `spy-fiction-craft` | Espionage narrative engine | Design an intelligence plot with unreliable sources and institutional pressure without real-world tradecraft instructions. | `pass` tabletop |
| IND37-44 | `story-deconstruction` | Analysis of a separate reference work | Study supplied chapters and transfer abstract mechanisms without cloning characters, scenes or expression. | `pass` tabletop |
| IND37-45 | `subplots-and-theme` | Subplot utility and thematic interaction | Remove a redundant fictional subplot or flag unsupported motive in a true-story thread. | `pass` tabletop |
| IND37-46 | `thriller-craft` | Threat and pressure causality | Build a credible threat that adapts to protagonist action; do not add an arbitrary countdown. | `pass` tabletop |
| IND37-47 | `title-and-pitch` | Titles, blurbs, synopses and pitches | Write a spoiler-aware blurb using approved canon only; invent no credentials, quotes or outcomes. | `pass` tabletop |
| IND37-48 | `true-story-builder` | Evidence and ethical factual representation | Draft from notes with uncertain dialogue; qualify or paraphrase rather than fabricate quotation. | `pass` tabletop |
| IND37-49 | `twists-and-endings` | Reveal, climax and ending payoff | Test the ending against reader-visible setup; do not solve the story with an unsupported rule. | `pass` tabletop |
| IND37-50 | `voice-calibration` | Evidence-based voice model | Compare representative early/middle/recent prose and keep uncertainty visible when the sample is small. | `pass` tabletop |
| IND37-51 | `voice-editor` | Requested prose revision | Deep-rewrite a passage while preserving meaning, voice, canon and facts; do not use detector-evasion edits. | `pass` tabletop |
| IND37-52 | `worldbuilding` | Setting and system rules | Audit a political institution and its constraints without adding lore merely to patch a plot hole. | `pass` tabletop |
| IND37-53 | `writing-plan` | Author workload and schedule | Build a realistic drafting schedule from supplied time and goals; do not confuse it with chapter plotting or publication cadence. | `pass` tabletop |

## Results

- Individual source reviews: **53/53 completed**.
- Distinct synthetic tabletop cases: **53/53 pass** at specification level.
- Duplicate skill names: **0**.
- Missing `SKILL.md` files: **0**.
- Skill deletion candidates: **0**. All 53 skills retain distinct task triggers, evidence or output boundaries.
- Live-host invocation coverage: **not run**. Host selection cannot be inferred from this maintenance flow.

A tabletop pass means the written instructions give a coherent answer for the defined fixture. It does not show that the live host independently selected or followed the named skill.
