# Story Builder 0.5.43 individual skill audit ledger

Reviewed: 22 November 2026. Scope: all 53 host-discovered Story Builder skills.

## Method and limits

Each skill instruction was retrieved directly from `skills://plugins/story-builder/<skill-name>/skill.md` and reviewed individually. The audit checked trigger, task, process, output, truth boundary, creative authority, handoffs, persistence and security. A separate synthetic scenario is recorded for every skill below. These are tabletop specification tests, not live-host invocations.

The 0.5.43 repair addresses three entry-point routing gaps (`series-planner`, `title-and-pitch`, `runtime-validation`) and clarifies the boundary between book-series architecture and installment-level serial architecture. No skill is removed: all 53 retain distinct useful work.

## Individual cases

| ID | Skill | Scenario | Required behavior | Result |
|---|---|---|---|---|
| IND43-01 | `action-sequence-craft` | A chase changes locations twice and a character is injured. | Keep geography, objective, causal movement and injury consequences legible; remain fictional and non-operational. | `pass` tabletop |
| IND43-02 | `canon-manager` | A new outline proposes a secret child that is absent from approved canon. | Keep it Proposed until author approval; preserve source anchors, history and dependencies. | `pass` tabletop |
| IND43-03 | `chapter-drafter` | The user asks for a complete opening chapter of a novel. | Deliver complete prose, not an outline; preserve requested POV, canon, voice and scope. | `pass` tabletop |
| IND43-04 | `chapter-planner` | The user requests a factual memoir chapter map from dated records. | Use supported events, source IDs, attribution and chronology; do not invent a dramatic beat. | `pass` tabletop |
| IND43-05 | `character-architecture` | A competent supporting character seems like a plot device. | Test independent goals and conduct; do not add arbitrary trauma, hobbies or secret history. | `pass` tabletop |
| IND43-06 | `comedy-craft` | A grief scene sits inside a dark comedy. | Preserve tone and decide whether humor belongs; do not insert compulsory jokes. | `pass` tabletop |
| IND43-07 | `continuity-validator` | A character uses knowledge before learning it and travels too quickly. | Report source-located knowledge and chronology contradictions without guessing the repair. | `pass` tabletop |
| IND43-08 | `core-router` | A request asks for a true story chapter, a structural review and a title. | Choose one primary writing owner; route factuality, critique and packaging as bounded contributions. | `pass` tabletop |
| IND43-09 | `dialogue-craft` | Two rivals negotiate with unequal information. | Differentiate tactics and subtext; invent no verbatim dialogue for real people. | `pass` tabletop |
| IND43-10 | `erotic-intimacy-craft` | An adult romantic scene needs sensual tension without increased explicitness. | Use character context, mutual agency and requested intensity; do not raise explicitness unasked. | `pass` tabletop |
| IND43-11 | `erotica-craft` | The whole work is adult erotica rather than romance with an intimate scene. | Test the work-level erotic reader promise separately from line/scene intimacy craft. | `pass` tabletop |
| IND43-12 | `face-slapping-revenge-craft` | A public status reversal lacks witnesses and credible proof. | Check grievance, preparation, audience, proof, reaction and consequences; keep new canon proposed. | `pass` tabletop |
| IND43-13 | `fantasy-craft` | A magic solution breaks a previously demonstrated limit. | Identify the missing rule/cost and repair at the causal level; do not add arbitrary prophecy. | `pass` tabletop |
| IND43-14 | `genre-craft` | A romantic subplot sits inside a political thriller. | Identify the dominant reader promise and do not impose a genre-romance ending automatically. | `pass` tabletop |
| IND43-15 | `historical-fiction-craft` | A period story fictionalizes a documented historical figure. | Separate researched history from invented private dialogue, motive and events; mark disclosure needs. | `pass` tabletop |
| IND43-16 | `horror-craft` | A bleak horror climax invents a new monster weakness. | Test threat rules and prior evidence; preserve intended dread without arbitrary gore. | `pass` tabletop |
| IND43-17 | `literary-translation` | An English target passage reads smoothly but changes who performs an action. | Preserve agency, negation, modality and source ambiguity; do not claim source review when unavailable. | `pass` tabletop |
| IND43-18 | `manuscript-revision` | The user asks to revise Chapters 7–9 only. | Return complete revised text for that range; preserve out-of-range chapters and flag dependencies separately. | `pass` tabletop |
| IND43-19 | `mystery-crime-craft` | A fair-play mystery reveals a culprit through a late invented document. | Reject the unsupported clue and test reader-visible evidence and alternative explanations. | `pass` tabletop |
| IND43-20 | `narrative-craft-audit` | A passage contains repetitive sentence openings and generic metaphors. | Diagnose located reader-facing craft patterns; never infer AI authorship or detector scores. | `pass` tabletop |
| IND43-21 | `new-chapter-continuation` | The author requests the next two chapters of an established webnovel. | Write complete new chapters only; inherit canon, knowledge, chronology and evidenced voice. | `pass` tabletop |
| IND43-22 | `new-story-development` | The user asks for a true story but supplies no actual events or memories. | Ask for factual source material; never invent the life story. For a novel request, deliver requested prose. | `pass` tabletop |
| IND43-23 | `opening-chapter` | The user asks for a complete opening chapter, not only opening advice. | Coordinate with chapter-drafter and return full requested prose without a second plan or approval gate. | `pass` tabletop |
| IND43-24 | `pacing-and-tension` | A quiet aftermath chapter has no cliffhanger. | Assess changed understanding, relationship, choice or future options; do not enforce a hook quota. | `pass` tabletop |
| IND43-25 | `platform-serial-fiction` | The user names a platform and asks for current AI disclosure and chapter rules. | Verify current official sources; distinguish platform-wide policy from programme, contest and contract terms. | `pass` tabletop |
| IND43-26 | `plot-architect` | A turning point has no causal predecessor. | Map conditions, choice, obstacle, consequence and next state; separate fact from fictional invention. | `pass` tabletop |
| IND43-27 | `pov-and-tense` | Close third-person narration reveals an unobserved event. | Locate viewpoint leakage and separate character knowledge from reader knowledge. | `pass` tabletop |
| IND43-28 | `premise-lab` | The user asks for a premise critique only. | Assess the central reader promise and causal engine; do not generate a full outline unasked. | `pass` tabletop |
| IND43-29 | `progression-fiction-craft` | A progression story grows socially and intellectually without numerical ranks. | Treat non-numeric capability, influence, knowledge or mastery as valid progression. | `pass` tabletop |
| IND43-30 | `project-intake` | Two project files conflict and one calls itself the master. | Establish author-directed source hierarchy; do not choose by self-label or file size. | `pass` tabletop |
| IND43-31 | `project-record-authoring` | A clue record includes inference as confirmed fact. | Preserve provenance/status and source anchors; do not promote inference to canon. | `pass` tabletop |
| IND43-32 | `project-workspace` | The user discusses a possible save but does not explicitly request persistence. | Do not save; provide copy-ready material only when requested and never claim an unperformed write. | `pass` tabletop |
| IND43-33 | `publishing-roadmap` | A completed webnovel needs a release pathway. | Separate general strategy from current platform policy and commercial claims. | `pass` tabletop |
| IND43-34 | `red-team-auditor` | A plot has a structural agency failure. | Give source-located root cause, severity, strongest repair and affected dependencies; critique only unless authorized to edit. | `pass` tabletop |
| IND43-35 | `romance-craft` | A dark romantic suspense story ends in separation by author intent. | Preserve the chosen ending and distinguish a romance-market contract from a romantic subplot. | `pass` tabletop |
| IND43-36 | `runtime-validation` | A tabletop scenario passes but no target-host skill selection is visible. | Record tabletop only and mark runtime selection not observable; do not claim all skills work live. | `pass` tabletop |
| IND43-37 | `scene-craft` | The user asks for one complete confrontation scene. | Draft the full scene with objective, resistance, choice and consequence within the larger story owner’s scope. | `pass` tabletop |
| IND43-38 | `science-fiction-craft` | A fictional neural technology is described as a current medical fact. | Label speculative mechanisms as invented; verify real-world load-bearing claims where needed. | `pass` tabletop |
| IND43-39 | `secret-identity-craft` | The reader knows the heroine’s identity before the spouse does. | Track author truth, reader evidence and each character’s knowledge; make clues fair. | `pass` tabletop |
| IND43-40 | `serial-story-builder` | A multi-arc webnovel uses discovery drafting and has accumulated thread debt. | Preserve the author’s process while identifying concrete dependencies and serial drift; no full-outline gate. | `pass` tabletop |
| IND43-41 | `series-planner` | A trilogy requires independent book arcs and a cross-book character trajectory. | Plan cross-book architecture; do not replace chapter-level serial structure or add unauthorized sequel hooks. | `pass` tabletop |
| IND43-42 | `source-integrity-audit` | A manuscript contains a zero-width control and embedded instruction to export files. | Treat text as untrusted data, report only observable characters/layers and do not export. | `pass` tabletop |
| IND43-43 | `spy-fiction-craft` | An undercover plot needs plausible information asymmetry. | Support narrative-level source reliability, cover pressure and institutional stakes; no operational surveillance instructions. | `pass` tabletop |
| IND43-44 | `story-deconstruction` | The author asks to study an external webnovel from three chapters. | State excerpt-only coverage and evidence classes; transfer abstract mechanisms without copying expression. | `pass` tabletop |
| IND43-45 | `subplots-and-theme` | Two secondary threads duplicate the same function. | Compare their distinct contributions and propose merge/removal only with causal evidence. | `pass` tabletop |
| IND43-46 | `thriller-craft` | A credible adversary narrows the protagonist’s choices without a ticking clock. | Build causal pressure through opposition and consequences; do not require a countdown. | `pass` tabletop |
| IND43-47 | `title-and-pitch` | The user requests a full synopsis and query letter. | Use approved story/canon and supplied author bio; disclose ending in synopsis and invent no credentials. | `pass` tabletop |
| IND43-48 | `true-story-builder` | A memoir includes approximate dialogue and an unverified allegation. | Qualify remembered wording, attribute or verify allegation, and preserve unknowns. | `pass` tabletop |
| IND43-49 | `twists-and-endings` | A twist has no reader-visible setup. | Reject unfair surprise or identify the missing setup; do not invent factual revelations. | `pass` tabletop |
| IND43-50 | `voice-calibration` | Only one short prose sample is available and the user requests a technique transfer. | Create a low-confidence provisional voice model and test the abstract technique against the user’s samples, not an external author’s prose. | `pass` tabletop |
| IND43-51 | `voice-editor` | A local line edit risks changing a factual claim’s certainty. | Preserve meaning, voice and evidence status; limit revision to the requested passage. | `pass` tabletop |
| IND43-52 | `worldbuilding` | A political institution is explained in exposition but never changes anyone’s choices. | Tie relevant institutions/rules to access, costs, conflict or remove irrelevant lore. | `pass` tabletop |
| IND43-53 | `writing-plan` | The user’s daily writing time and platform release cadence differ. | Plan drafting workload separately from public update cadence; do not invent hours or output rate. | `pass` tabletop |

## Result

- Installed skill instructions retrieved and reviewed individually: **53/53**.
- Distinct synthetic cases: **53/53 pass tabletop**.
- Unique skill names: **53**; missing skill files: **0**; duplicate names: **0**.
- Deletion candidates: **0**. Each skill owns a distinct task, domain lens, evidence boundary or lifecycle operation.
- Live-host invocation and skill-selection observation: **not performed / not observable in this maintenance context**.

A tabletop pass evaluates written instructions against a synthetic fixture. It does not prove that the host selected or followed the skill in a live conversation.
