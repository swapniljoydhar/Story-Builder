# External Writing-Tool and Craft Research Review

Reviewed: 20 November 2026. This is a research and design record for Story Builder 0.5.28. It records what was inspected, what was useful, what was rejected and the limits of the evidence. No third-party skill file, agent, script or repository was copied wholesale into Story Builder.

## 1. The five requested GitHub repositories

### `imbad0202/academic-research-skills`
- **What it is:** a large Claude Code research/paper-writing system with planning, drafting, peer-review, evidence/citation and source-claim audit stages.
- **License observed:** Creative Commons Attribution-NonCommercial 4.0. This is a noncommercial license. Story Builder is intended to support work that may later be commercially published, so its files are not imported or adapted as package content.
- **Useful general lesson:** separate a claim from the source that supposedly supports it, preserve a provenance trail, and retain human responsibility for factual claims. Story Builder already implements the narrative equivalent in `true-story-builder`, source registers and source integrity rules.
- **Decision:** no package material imported. Research-paper workflows and mandatory Socratic planning are not suitable defaults for direct fiction drafting.
- Source: https://github.com/imbad0202/academic-research-skills

### `danielrosehill/Claude-Content-Writing-Plugin`
- **What it is:** a prose/publishing plugin with drafting, versions, proofreading, voice/tone guidance, workspace scaffolding and a staged editorial pipeline.
- **License check:** no root `LICENSE` file was found at the inspected repository path; the README did not establish a license grant. No code or substantial text is copied.
- **Useful general lesson:** keep source drafts immutable, make intermediate revisions inspectable, and let writers choose which editorial passes to run.
- **Decision:** no direct import. Story Builder already has scope-limited revision and opt-in project persistence; the staged-pipeline concept informs optional, user-controlled QA rather than a mandatory chain of agents or file writes.
- Source: https://github.com/danielrosehill/Claude-Content-Writing-Plugin

### `IrtezaAsadRizvi/article-writing-skills`
- **What it is:** a small MIT-licensed collection containing one article-writing skill modeled on a named public engineer's style and thinking process.
- **Useful general lesson:** learn transferable reasoning and explanation methods rather than copying surface mannerisms. Story Builder's `story-deconstruction` and `voice-calibration` already distinguish transferable techniques from expression and impersonation.
- **Decision:** no style-imitation skill imported. A public person's recognizable voice is not an appropriate default writing target, and technical-article framing does not supply a fiction-specific workflow.
- Source: https://github.com/IrtezaAsadRizvi/article-writing-skills

### `alirezarezvani/claude-skills`
- **What it is:** a broad MIT-licensed collection of hundreds of skills, agents and scripts focused mainly on engineering, product, marketing, compliance, finance and executive workflows.
- **Useful general lesson:** test whether a skill activates on natural-language requests and keep evidence of what was actually tested. Story Builder already has a 44-skill manual regression model; the current package has no runtime to execute the repository's scripts.
- **Decision:** no skills, scripts or dependencies imported. The repository is not primarily a fiction-writing toolkit, and adding its code would change Story Builder's skills-only architecture and threat model.
- Source: https://github.com/alirezarezvani/claude-skills

### `rhavekost/author-toolkit`
- **What it is:** an MIT-licensed author toolkit with fiction workshop, character archetype, story-structure, narrative-nonfiction and prose-mechanics skills. Its thriller reference specifically discusses spy-fiction conventions, information control, cover identities, double lives, moral cost and action/recovery rhythm.
- **Useful general lessons:** make editorial roles bounded; keep a project bible connected to continuity; model spy tension through information and betrayal as well as physical threat; treat a double life as an emotional and logistical burden; define what each participant wants from a fight; and ground action in space, purpose and consequence.
- **Decision:** abstract craft concepts informed new Story Builder specialists. No source text, scripts or vendored `avoid-ai-writing` content is copied. Fixed three-pass stopping rules, mandatory beat percentages, automatic workspace persistence, and the assumption that every chapter needs a hook were rejected because they conflict with Story Builder's author-authority, continuity and proportionate-depth contracts.
- Sources: https://github.com/rhavekost/author-toolkit and https://github.com/rhavekost/author-toolkit/blob/main/skills/fiction-workshop/references/thriller-craft.md

## 2. Adult erotic fiction and intimacy craft

The review distinguished three connected but different jobs:
- `erotic-intimacy-craft`: line-level erotic effect, contextual subtext, flirtation and consensual adult intimacy scenes;
- `erotica-craft`: the reader promise and narrative design of a work whose primary mode is adult erotic fiction or erotic romance;
- `romance-craft`: the relationship arc, independent character agency, conflict, trust and ending contract.

Craft sources consulted:
- Literary Hub's “How to Write a Good Sex Scene” (11 February 2025), a round-up of 25 writers. The useful shared concerns include specific character desire, physical clarity, point of view, scene rhythm and the difference between a sequence of acts and an experience readers can enter. https://lithub.com/how-to-write-a-good-sex-scene/
- Yael van der Wouden's “You’ll Need More Than That Reverse Cowgirl” (28 May 2024), on motivation, tension, character specificity, discomfort and the limits of external attraction or obstacles alone. https://lithub.com/youll-need-more-than-that-reverse-cowgirl-the-craft-of-writing-actually-good-sex-scenes/
- Jessi Rita Hoffman's Jane Friedman article on avoiding melodramatic love scenes, which stresses restraint, dialogue subtext, selective description and consistent physical staging. https://janefriedman.com/write-love-scene/
- Raven Belasco's Publishers Weekly article (8 August 2025) on matching explicitness to reader expectations and a book's tone. https://www.publishersweekly.com/pw/by-topic/authors/pw-select/article/98372-writing-sex-scenes.html
- Romance Writers of America's romance definition and its distinction between erotic romance and other heat levels. https://www.rwa.org/about-romance-fiction
- Reddit's r/RomanceWriters discussions on slow burn and longing were treated as anecdotal practitioner/community input, not representative reader research. Examples: https://www.reddit.com/r/RomanceWriters/comments/1x4ps2t/any_general_advice_on_how_to_write_a_slow_burn/ and https://www.reddit.com/r/RomanceWriters/comments/1qnz40v/how_do_you_create_longing_and_tension_in_a/

Design decisions: keep explicitness user-directed; distinguish romance from erotic romance and erotica; make desire specific; preserve character voice and physical geography; treat consent and agency clearly; use variation rather than a repetitive set-piece ladder; and give the aftermath a meaningful role where the story needs one. No research source establishes a universal formula for erotic writing.

## 3. Spy fiction and secret identities

Sources consulted:
- The International Spy Museum's public espionage facts distinguish a recruited source/agent/asset from a professional intelligence officer, and explain the broad intelligence context. https://www.spymuseum.org/education-programs/spy-resources/espionage-facts/
- Its spy-fiction author resources provide a starter guide and reading material. https://www.spymuseum.org/education-programs/educators/educator-resources/lesson-plans-activities/
- `rhavekost/author-toolkit`'s thriller reference informed the high-level model of source motives, cover/legend continuity, information control, double-life pressure, betrayal, moral complexity and recovery between action sequences. https://github.com/rhavekost/author-toolkit/blob/main/skills/fiction-workshop/references/thriller-craft.md
- Andrew Gelman's “On Spy Fiction” (18 November 2026) is a recent reader-critical discussion of genre expectations including tradecraft, betrayal and the varying role of twists. It is an individual reader's analysis, not a universal genre rule. https://statmodeling.stat.columbia.edu/2026/11/18/on-spy-fiction/
- Simon Willmetts, “The many realisms of John le Carré” (2023), examines distinctions between spy realism and spy-romance conventions. https://doi.org/10.1080/02684527.2022.2151755
- Recent Spybrary writer interviews were consulted as practitioner perspectives, not technical authorities. https://spybrary.com/merle-nygate-spy-fiction/ and https://spybrary.com/jon-weaving-on-writing-spy-fiction/

Design decisions: distinguish agents/assets from officers; make information reliability and institutional incentives plot-bearing; keep cover identities maintainable; treat technical practice as setting-specific and verifiable; do not turn fiction assistance into step-by-step operational guidance for real-world evasion, surveillance or covert activity; and separate the espionage story engine from identity-reveal craft.

## 4. Romance craft

Sources consulted:
- Romance Writers of America defines genre romance through a central love story and an emotionally satisfying, optimistic ending; its subgenre guidance includes erotic romance and romantic suspense. This is an important market definition, not a rule for every work with romantic material. https://www.rwa.org/about-romance-fiction
- Anne Gracie's Writer's Digest discussion of maintaining romantic tension (23 May 2024) focuses on how characters reach the relationship outcome rather than simply whether they will. https://www.writersdigest.com/write-better-fiction/12-tips-for-creating-and-maintaining-romantic-tension-in-fiction
- Writing Excuses discussions of romance and character relationships offer practitioner models for compatibility/friction, differing relationship needs, reader investment and the life of a relationship after an HEA. https://writingexcuses.com/writing-excuses-5-31-writing-romance/ and https://writingexcuses.com/13-26-character-relationships/
- Jane Friedman on love-scene craft, cited above, adds restraint, subtext and specific shared concerns.
- Reddit slow-burn discussions give individual examples of incremental moments, setbacks and the risk of resetting tension; they are anecdotal rather than universal. Links are listed above.

Design decisions: distinguish a romance novel from a romantic subplot or romantic tragedy; map each lead's goals and agency independently; use chemistry through choices and particular attention; make conflict credible; let slow burn accumulate instead of resetting; and preserve the intended ending, including dark or tragic outcomes when the author chooses them.

## 5. Face-slapping / public reversal in webnovels

Sources consulted:
- ScrollNovels' “What Is Face-Slapping in Webnovels? (And How to Write It)” (14 October 2026) describes the public audience, escalation, reveal, reaction and consequence sequence, as well as quieter reversals, varied mechanisms, occasional failure, costs and spacing. https://www.scrollnovels.com/blog/face-slapping-webnovel
- TeaNovel's Chinese-webnovel trope glossary discusses face (面子) as dignity/status and face-slapping as a public humiliation reversal. https://read.teanovel.com/blog/chinese-webnovel-tropes-explained
- The returned `ChineseNovelGuide` glossary provided a compact overview of common face-slap mechanisms, but was treated as a secondary explanatory source rather than a research study. https://chinesenovelguide.com/tropes/face-slapping/

Design decisions: treat face-slapping as a trope/payoff engine, not a complete genre; establish a grievance and meaningful witnesses; earn the reversal through previously planted skill/evidence/choice; ensure the opponent has credible incentives; make the audience reaction individual; give the victory consequences; vary the mechanism and allow quiet or failed moments; avoid repeated crowd-gasp scenes and unearned power escalation.

## 6. Action and combat craft

Sources consulted:
- Writing Excuses 10.33, “Combat, with Marie Brennan,” asks writers to define what each participant wants from the fight and emphasizes clear spatial environment and purpose. https://writingexcuses.com/writing-excuses-10-33-combat-with-marie-brennan/
- WriteLoom's action-scene guide (updated 3 June 2026) stresses clear geography, stakes, close viewpoint and followable rather than exhaustive choreography. https://writeloom.app/knowledge/book-planning-and-story-development/how-do-i-write-an-action-scene
- Andy Coughlan's “How to write action scenes that work” highlights spatial clarity, emotional throughline, use of environment and cutting play-by-play repetition. https://andycoughlan.com/how-to-write-action-scenes-that-work
- The Writing Excuses discussion is the stronger craft anchor; recent editorial blogs are treated as corroborating practitioner guidance, not rules.

Design decisions: define objective and failure cost before choreography; establish an understandable arena; track action through cause and response; keep the POV constrained; use rhythm rather than a universal short-sentence rule; and preserve injury, resource, time and relationship consequences.

## 7. Scope and limits

This is a curated first pass across the user's requested specialties and major genre families, not an exhaustive survey of every writing forum, subgenre, platform or language community. Reddit and author interviews are anecdotal. Market performance, reader demand, platform revenue and platform policy are not inferred from these craft sources. No commercial or platform success is promised.

## 8. Additional practitioner and community cross-check

A second targeted search checked recent author and community discussions to see whether the six specialist methods missed practical concerns. Community posts are anecdotal signals, not authoritative standards or representative reader research.

### Romance and slow burn
- A 13 October 2026 `r/RomanceWriters` thread discusses accumulating small moments and warns against resetting established tension between encounters. This informed the slow-burn principle that each new interaction should preserve what the characters have learned, even when progress pauses. https://www.reddit.com/r/RomanceWriters/comments/1x4ps2t/any_general_advice_on_how_to_write_a_slow_burn/
- A 26 May 2026 `r/RomanceWriters` thread asks how to plot the middle of a romance, reinforcing the need for a plot engine and meaningful relationship movement rather than a sequence of disconnected chemistry scenes. https://www.reddit.com/r/RomanceWriters/comments/1tnr150/anyone_who_writes_romance_how_are_you_plotting/
- A 29 August 2026 dark-romance discussion illustrates that readers' expectations around HEA, toxicity and romantic focus are not uniform. It reinforces the need to preserve the author's declared genre/ending contract and not infer universal reader consent or market expectations from a small thread. https://www.reddit.com/r/RomanceWriters/comments/1w1ylun/how_to_do_dark_romance_right/

### Erotic and intimate fiction
- A 6 March 2026 `r/romanceauthors` discussion raises a specific voice problem: explicit language can feel false when the viewpoint character's established vocabulary is guarded, cynical or otherwise unlike generic romance prose. This supports character-specific erotic diction rather than a shared seductive template. https://www.reddit.com/r/romanceauthors/comments/1rmtzky/spice_scenes_for_difficult_characters/
- A 8 February 2025 `r/writing` thread discusses matching descriptive depth to what the sexual scene contributes to plot/character, including fade-to-black and soft-focus alternatives. It is a broad writing discussion, not erotica-specific technical authority. https://www.reddit.com/r/writing/comments/1ikdoy3/how_to_write_sex_scenes/
- The prior Literary Hub, Jane Friedman, Publishers Weekly and RWA sources remain the stronger craft/market-definition anchors. The community evidence strengthens the case for voice fidelity and author-controlled explicitness, not for a universal detail level.

### Secret identity and hidden information
- A 26 April 2026 `r/writing` discussion asks how to conceal information without cheating the reader. Replies emphasize planting small observable breadcrumbs, giving the narrator a believable reason for withholding information, and allowing readers to reconstruct the truth after the reveal. This supports the identity matrix and reader-visible clue checks; it does not establish a single correct reveal technique. https://www.reddit.com/r/writing/comments/1swapyn/concealing_information_from_the_reader/

### Spy fiction
- *Studies in Intelligence* (CIA Center for the Study of Intelligence), March 2024 extracts include a section on spy fiction and its capacity to explore motives, loyalties, institutional weaknesses and professional self-understanding. This is a useful primary institutional perspective on why the genre has more to offer than gadgets and tradecraft jargon; it is not a prescriptive writing manual. https://www.cia.gov/resources/csi/static/UNCLASSIFIED-EXTRACTS-Studies-68-1-March-2024-web.pdf
- Jago Morrison's 2025 article on Stella Rimington's *At Risk* examines how an experienced intelligence leader used fiction to represent the tension between security threats, legality and public trust. This informed the specialist's focus on institutional pressures and the political/moral meaning of intelligence work. https://doi.org/10.1177/03061973251337845
- Alan Burton, Huw Dylan and Jago Morrison's 2024 article examines writers as intermediaries between secret institutions and the public sphere, supporting the treatment of espionage fiction as representation shaped by access, institutional interests and public legitimacy. https://doi.org/10.1080/02684527.2023.2292388

### Action and fight scenes
- A 20 March 2025 `r/writing` post by fantasy author David Dalglish offers practitioner advice on fight scenes; it was used as a prompt for the value of movement clarity and selective description rather than exhaustive choreography. https://www.reddit.com/r/writing/comments/1jfsad3/some_advice_on_writing_a_fight_scene_from_a_15/
- An August 2026 `r/writingadvice` thread focuses on geography and multi-person action. A high-rated reply recommends describing decisive beats rather than every exchange and thinking of a fight as changing initiative. This is anecdotal, but aligns with the scene-craft principle of legible spatial changes. https://www.reddit.com/r/writingadvice/comments/1vmu5u0/writing_dynamic_actionfight_scenes/
- A 2026 action-scene craft article frames action as decisions under pressure, with objective, blocked options, choice and state change. It corroborates the stronger craft rationale for action sequences. https://orbitalranch.studio/reference/story-builder/action-scenes-decisions-under-pressure/

## 9. Research confidence

The best-supported additions are process distinctions: relationship-arc design versus prose execution; whole-work erotica versus line/scene-level erotic subtext; espionage information and institutional logic versus operational instruction; identity concealment versus general twist design; face-slapping as a public/status-reversal trope rather than an entire genre; and action as spatially clear decisions with persistent consequences. Individual blogs, author interviews and forum posts provide examples and questions, not proof of universal reader response. This remains a curated first pass rather than an exhaustive survey of every genre community or writing tradition.
