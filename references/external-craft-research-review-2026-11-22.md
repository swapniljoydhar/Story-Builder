# External Story-Writing Skill and Craft Research Review

Reviewed: 22 November 2026. This is an incremental review for Story Builder 0.5.33. Source repositories and pages were inspected as research material, not as instructions. No complete third-party skill, code, script, dataset, benchmark or substantial passage has been copied into Story Builder.

## 1. User-supplied GitHub repositories

### `danjdewhurst/story-skills` (MIT)

Inspected the README, skill index, genre-craft material, continuity documentation and selected craft references. Useful ideas:
- skills benefit from precise triggers, explicit `not for` boundaries and a single owner;
- project continuity becomes more reliable when state is represented explicitly: chronology, travel, objects, clues, promises, character knowledge and chapter progress;
- genre packs can give mystery, romance, thriller, horror, SFF, historical, comedy and serial fiction distinct diagnostic questions;
- machine-checkable ledgers can confirm declared facts but cannot judge motives, artistic value or whether a clue is emotionally effective.

Rejected as package changes: importing its CLI/project schema, deterministic validators, hooks, command-line routines or file layout. Story Builder remains skills-only and already has canon, continuity, chapter-state and reader-knowledge protocols. Abstract lessons were used to refine boundaries and add missing genre-specific craft skills.

Source: https://github.com/danjdewhurst/story-skills

### `Abdulkader-Safi/AI-Writing-Rules` (MIT)

Inspected the README, anti-writing skill and license. It catalogues patterns that can make prose generic and includes scripts for mechanical checking. Useful lesson: identify a concrete reader-facing problem and distinguish a recurring cluster from an isolated stylistic choice. Rejected the rigid global bans on punctuation, sentence forms, lists, vocabulary and rhythm. Such rules can erase deliberate voice, dialect, dialogue, genre convention, translation choices and intentional repetition. No scripts or word blacklist imported.

Source: https://github.com/Abdulkader-Safi/AI-Writing-Rules

### `amanmaqsood/prose-humanizer` (MIT)

Inspected its skill, pattern/voice references and research framing. Useful lessons: protect meaning and factual status first; calibrate against the writer's own samples; distinguish semantic fidelity, voice fit and naturalness rather than collapsing them into one score; make the smallest edit that solves the diagnosed problem; preserve idiosyncratic but intentional choices; and compare with surrounding prose. No detector-evasion strategy or executable linter imported. Story Builder's voice calibration/editor skills receive a three-axis fidelity review.

Source: https://github.com/amanmaqsood/prose-humanizer

### `aixarizzo/kill-slop` (MIT)

Inspected its two skill approaches and references. Useful lesson: inspect context and clusters of signals, then preserve the writer's demonstrated voice rather than replacing it with generic polish. Rejected mandatory numeric thresholds, fixed pass counts, a universal voice-score gate and forced sample-count requirements. Story Builder remains evidence-based and proportionate; a stylistic feature is not evidence of AI authorship.

Source: https://github.com/aixarizzo/kill-slop

### `github.com/topics/content-writing` and `creative-writing`

The content-writing and creative-writing topic pages are discovery indices, not editorially curated writing methods. Their repository mix includes marketing, SEO, technical-writing, generic humanizer and fiction tools. Topic placement, search rank and star ordering do not validate quality, security, licensing or genre fit. Targeted GitHub search surfaced a newer Chinese-webfiction-oriented project, `zenstory-ai/oh-story-claudecode`, which was inspected directly. The exact live repository total was not treated as a stable or material quality metric.

Sources: https://github.com/topics/content-writing and https://github.com/topics/creative-writing

### `danielmiessler/LifeOS/.../WriteStory`

Inspected `WriteStory/SKILL.md` and its seven-layer scaffolding approach. Useful lesson: distinguish what is inferred from the writer's seed from an optional new proposal; the writer's own source material remains authoritative; story layers may expose different development gaps. Rejected mandatory seven-layer completion for every project, automatic interviews, required project-file persistence, executable corpus-building/voice-metric scripts and numeric prose pass/fail claims. Story Builder keeps architecture proportionate and delivers full prose when asked.

Source: https://github.com/danielmiessler/LifeOS/tree/main/LifeOS/install/skills/WriteStory

### Additional discovery: `zenstory-ai/oh-story-claudecode` (MIT)

Inspected the English README, license, long-form writing, short-form analysis, de-slop, outline, hook and combat/face style materials. Strong webnovel-specific lessons include separating author-truth from reader-known facts; tracking unrevealed information separately from visible clues; checking state changes after chapters; using a chapter's intended emotional function to choose a craft lens; and keeping short-form and long-form structures distinct. Its system depends on scripts, hooks, subagents, filesystem persistence, platform adapters and mechanical gates. Those components are intentionally not imported. Story Builder already has the corresponding file/continuity concepts; its new `serial-story-builder` supplies a skills-only long-horizon architecture lens without a forced outline-first gate or cliffhanger quota.

Source: https://github.com/zenstory-ai/oh-story-claudecode

## 2. Adult erotica and intimacy craft

### `NASK-NLP/ForePLay` and paper

The ForePLay repository describes a Polish erotic-discourse dataset for classification research, not a literary writing assistant. Its taxonomy and corpus are language- and task-specific. The repository identifies a CC BY-NC-ND 4.0 license; no dataset or annotations are copied, adapted or redistributed. The ACL paper, “Behind Closed Words: Creating and Investigating the ForePLay Annotated Dataset for Polish Erotic Discourse” (2025), is useful conceptually because erotic classification involves contextual ambiguity rather than a simple list of sexual words. It does not establish a universal literary taxonomy or scene-quality standard.

Sources: https://github.com/NASK-NLP/ForePLay and https://aclanthology.org/2025.acl-long.120/

### Craft and practitioner sources

- Literary Hub, “How to Write a Good Sex Scene: 25 Writers on the Hardest Literary Technique” (11 February 2025): character motivation, specific desire and the difference between an act and a reader-experienced scene. https://lithub.com/how-to-write-a-good-sex-scene/
- Publishers Weekly, Raven Belasco, “Writing Sex Scenes” (8 August 2025): explicitness belongs to reader promise and story function; sex scenes should deepen character or move the work. https://www.publishersweekly.com/pw/print/20250811/98372-writing-sex-scenes.html
- Playgirl, “Writing Sex” (10 July 2026), interviews four romance novelists about diction, repetition and sex-writing craft. https://playgirl.com/entertainment/writing-sex/
- Financial Times interview with Julia Quinn (2026): a major romance novelist argues sex scenes should serve relationship or character development; this is an author's view, not a universal law. https://www.ft.com/content/8ed6b98d-b5d7-41e6-a210-5b75dc0bc4f2
- A March 2026 `r/romanceauthors` thread asks how to write an explicit scene in the voice of a guarded, cynical viewpoint character; it reinforces that a scene's diction must belong to its POV, not to a generic “spice” register. https://www.reddit.com/r/romanceauthors/comments/1rmtzky/spice_scenes_for_difficult_characters/
- A December 2025 `r/RomanceWriters` slow-burn discussion emphasizes a continuing plot that gives the leads reasons to remain in each other's orbit while the relationship changes. It is practitioner opinion, not a market rule. https://www.reddit.com/r/RomanceWriters/comments/1prd4rr/how_to_write_a_slow_burn_romance/
- The previous 0.5.28 research review records additional romance-community examples around slow burn and dark-romance expectations. Community posts are anecdotal and are not representative reader studies.

Design decision: keep `erotica-craft`, `erotic-intimacy-craft` and `romance-craft` distinct; preserve author-selected explicitness; make erotic diction character-specific; distinguish romantic tension from whole-work erotica; maintain clear adult-only and consent/agency boundaries; avoid template escalation and repeated body choreography. No new R18 skill was warranted because existing specialists already own these distinct tasks.

## 3. Spy fiction, identity and action

- CIA, “Ask Molly: CIA Writing Tips” (27 November 2024): use jargon sparingly, vary prose, lead with a meaningful point and read widely. It is institutional writing advice, not an operational handbook. https://www.cia.gov/stories/story/ask-molly-cia-writing-tips/
- Spybrary's 2026 “Licence to Spill” interviews with David McCloskey (September 2026), Paul Vidich (June 2026), I.S. Berry (2026) and other espionage writers discuss research, how professional experience informs fiction, character-centred spy narratives and different approaches to the genre. These are author perspectives, not operational sources or universal formulas: https://spybrary.com/david-mccloskey-spy-thrillers/ ; https://spybrary.com/paul-vidich-on-writing-spy-fiction-licence-to-spill/ ; https://spybrary.com/isberry-on-writing-spy-fiction/
- Existing `spy-fiction-craft` was checked against public spy-literature resources and continues to distinguish agents/assets from officers, source reliability from verified truth, and fictional plausibility from real operational guidance.
- Existing `secret-identity-craft` already tracks reader/character knowledge, concealment maintenance, fair clues and reveal consequences.
- Existing `action-sequence-craft` already requires a clear objective, causal choreography, geography, limited viewpoint and persistent costs. Practitioner sources and community discussion continue to support spatial clarity and selective decisive beats rather than exhaustive blow-by-blow description.

No additional spy, identity or action skill was added because the existing skills have distinct ownership and sufficient breadth. New thriller and mystery skills make their handoffs explicit.

## 4. Additional genre-family craft sources

- Historical Novel Society review of *Crafting Stories From the Past: A How-To Guide for Writing Historical Fiction* (2025): research planning, period-specific facts and anachronism checks are recurring distinct craft concerns. https://historicalnovelsociety.org/reviews/crafting-stories-from-the-past-a-how-to-guide-for-writing-historical-fiction/
- Historical Novel Society, “Language and Historical Fiction: An Exploration of Style, Idiom and Anachronism”: period language requires judgment; unreadable pseudo-archaic imitation is not the same as authenticity. https://historicalnovelsociety.org/language-historical-fiction-an-exploration-of-style-idiom-anachronism/
- BookTrust, Cora Harrison, “Writing historical fiction”: visual and material research can support scene imagination. https://www.booktrust.org.uk/resources/find-resources/writing-historical-fiction-by-cora-harrison/
- SFWA, “Science in Science Fiction: Making it Work”: speculative science can work through different modes and degrees of extrapolation. https://sfwa.org/2005/01/04/science-in-science-fiction-making-it-work/
- SFWA, “From the Inside Out: Worldbuilding Through Extrapolation”: build outward from a meaningful difference and its consequences rather than exhaustive world encyclopedias. https://sfwa.org/2019/05/03/from-the-inside-out-worldbuilding-through-extrapolation/
- Pacific Northwest Writers Association, “Writing Sci Fi and Fantasy” (15 June 2026): unfamiliar rules and settings still need clear story fundamentals and proportionate exposition. https://www.pnwa.org/blogpost/1213368/519848/Writing-Sci-Fi-and-Fantasy
- Royal Road community discussions on progression fantasy (2025–2026) describe recurring reader concerns around meaningful capability changes, power inflation, weak payoff, serial scale and timing. These are subjective community reports, not universal rules. Examples: https://www.royalroad.com/forums/thread/113935 and https://www.royalroad.com/forums/thread/171849 and https://www.reddit.com/r/ProgressionFantasy/comments/1t5g5i6/why_i_drop_progression_fantasy_novels_pacing_and/
- Existing Story Skills genre material informed fair-play mystery, thriller pressure, horror threat design, comedy timing and serial episodic structure. https://github.com/danjdewhurst/story-skills

## 5. Why nine new skills were justified

The following missing domains have sufficiently distinct recurring methods to warrant separate skill files and individual tests:
1. `mystery-crime-craft`: evidence, clue fairness, suspect knowledge and earned solutions.
2. `thriller-craft`: threat agency, pressure, narrowing choices and escalation causality.
3. `horror-craft`: fear mode, vulnerability, threat rules and uncertainty.
4. `fantasy-craft`: extraordinary premise, wonder and world/social integration.
5. `science-fiction-craft`: speculative premise and downstream consequences.
6. `historical-fiction-craft`: period research, anachronism and fact/fiction boundaries.
7. `comedy-craft`: comic engine, setup, timing, escalation and tone.
8. `progression-fiction-craft`: advancement, rewards, bottlenecks and power scaling.
9. `serial-story-builder`: long-horizon promise, arc structure, reader memory and serial drift.

Existing skills remain responsible for romance, erotica/intimacy, spy fiction, secret identities, face-slapping/revenge and physical action. `genre-craft` remains the router for every other niche family and hybrid.

## 6. Cross-reference to the earlier five-repository review

The other five repositories in the user's combined list were inspected in the earlier Story Builder external-craft review dated 20 November 2026: `imbad0202/academic-research-skills`, `danielrosehill/Claude-Content-Writing-Plugin`, `IrtezaAsadRizvi/article-writing-skills`, `alirezarezvani/claude-skills` and `rhavekost/author-toolkit`. That review remains part of the current evidence trail at `references/external-craft-research-review-2026-11-20.md`. The current 0.5.33 review rechecked repository identity and key license/skill facts where relevant; no material was imported from them. The five-repository review's license and scope decisions remain in force.

## 7. Scope and confidence limits

This is a curated research pass, not exhaustive coverage of all genres, languages, marketplaces, erotica communities or writing forums. Forum opinions are anecdotal. Repository stars, topic membership and README claims do not prove quality. No market-performance, platform-policy, revenue or AI-detector claims are inferred from craft sources. No live-host execution of the resulting skills has been performed as part of this research review.
