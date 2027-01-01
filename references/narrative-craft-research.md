# Research notes: AI-assisted fiction, narrative craft, and long-form quality

Last reviewed: 2026-11-09

## Purpose and boundary

This reference helps Story Builder diagnose and improve fiction. It is **not** an authorship detector and is not a guide to concealing AI involvement. A stylistic or narrative feature is never, by itself, proof that a passage was AI-written. Human writers can use the same patterns, and generated or AI-assisted work can vary widely.

Use studies as prompts for editorial questions, not as universal laws or targets to optimize. The studies below differ in model generation date, genre, language, text length, human comparison group, and evaluation method. Several investigate short stories or controlled prompts rather than professional novels. Preserve the intended genre, voice, ambiguity, formal experimentation, and authorial decisions.

## 1. Plot distinctiveness and repeated story patterns

**Xu, Weijia, Nebojsa Jojic, Sudha Rao, Chris Brockett, and Bill Dolan. 2025. “Echoes in AI: Quantifying Lack of Plot Diversity in LLM Outputs.” Proceedings of the National Academy of Sciences 122(35): e2504966122.**

- **Scope:** 100 short stories; generations from GPT-4 and LLaMA-3 compared with human-written stories.
- **Finding:** generated stories reused combinations of plot elements across generations more often than the human comparison set. The authors proposed a Sui Generis score to estimate how distinctive a plot element is relative to alternative outputs from the same model. Its ranking correlated moderately with human judgments of surprise.
- **Craft questions:** Does the story have a particular causal engine, or could the same chain of events work unchanged after swapping the protagonist, setting, and central constraint? Do decisions create costs that shape later choices? Are turns consequences of earlier choices, constraints, and relationships?
- **Do not:** chase rarity, randomness, shock, or novelty for its own sake. A familiar trope can feel specific through its mechanism, viewpoint, social consequence, cost, and execution.
- **Limits:** short stories and two model families do not establish a universal measure of originality in novels.
- **Sources:** https://www.pnas.org/doi/10.1073/pnas.2504966122 ; https://www.microsoft.com/en-us/research/publication/echoes-in-ai-quantifying-lack-of-plot-diversity-in-llm-outputs/

## 2. Long-form quality drift and repetition

**Wang, Wenqing, Mingqi Gao, Xinyu Hu, and Xiaojun Wan. 2025. “Towards A ‘Novel’ Benchmark: Evaluating Literary Fiction with Large Language Models.” Findings of ACL 2025, 21648–21673.**

- **Scope:** bilingual dataset of 500 fiction pieces, including human-authored, model-generated, and human-AI collaborative work. The English pieces averaged about 6,339 words; the study's fiction range extended up to 20,000 words/characters across seven genres. This is not a benchmark of full commercial novels.
- **Framework:** macro-level narrative complexity, creativity, and emotional resonance; meso-level plot, character development, and setting; micro-level grammaticality, fluency, and linguistic diversity; plus overall quality.
- **Finding:** evaluated model-generated samples showed a “high-starting, low-ending” pattern. Stronger performance tended to occur in the earlier part of the text; the authors discuss overlap with earlier content and repetitive narration as contributors to later decline. Their analysis also notes homogeneous positivity and fragmented narration in some samples.
- **Craft questions:** Compare opening, middle, and ending. Do scenes repeat the same emotional or tactical function? Does exposition restate what the reader already knows? Do later chapters change the available choices and consequences, or replay an earlier pattern?
- **Do not:** treat 40–60% as a universal failure point or presume every AI-assisted manuscript declines. Audit the whole available range.
- **Source:** https://aclanthology.org/2025.findings-acl.1114/ ; DOI: https://doi.org/10.18653/v1/2025.findings-acl.1114

## 3. Character portrayal: beyond a list of traits

**Brei, Anneliese, Abhisheik Sharma, Nicholas Sanaie, Lu Wang, and Snigdha Chaturvedi. 2026. “CASPER in the Machine: Insights into Character Variety in LLM-Generated Stories.” Proceedings of ACL 2026, 14815–14840.**

- **Scope:** analysis of generated short stories from seven models and a comparison set of human-written stories, focusing on protagonist portrayal.
- **Framework:** eight flexible pairs of character-portrayal dimensions: stylization/naturalism; coherence/incoherence; wholeness/fragmentariness; literalness/symbolism; complexity/simplicity; transparency/opacity; dynamism/staticism; closure/openness.
- **Finding and interpretation:** the authors report tendencies in their generated-story sample toward stylized protagonists, visible change, and definite closure. These patterns can create a sense that every protagonist must visibly grow or deliver a lesson. They are tendencies in a dataset, not rules for good character writing.
- **Craft questions:** What kind of portrayal serves this character and story? Is a character's change earned by choices and consequences? Does every supporting character receive an unnecessary growth arc? Is an unresolved, opaque, static, fragmented, symbolic, or deliberately simple portrayal intentional and effective?
- **Do not:** force every character to grow, confess, become morally improved, or receive closure. Do not make everyone mysterious or contradictory in the name of complexity.
- **Source:** https://aclanthology.org/2026.acl-long.675/ ; DOI: https://doi.org/10.18653/v1/2026.acl-long.675

## 4. Long-story consistency failures

**Li, Junjie, Xinrui Guo, Yuhao Wu, Roy Ka-Wei Lee, Hongzhi Li, and Yutao Xie. 2026. “Lost in Stories: Consistency Bugs in Long Story Generation by LLMs.” Findings of ACL 2026, 8400–8428.**

- **Scope:** ConStory-Bench contains 2,000 prompts across generation, continuation, expansion, and completion scenarios, targeting stories around 8,000–10,000 words.
- **Taxonomy:** five categories and 19 subtypes involving timeline/plot logic, characterization, worldbuilding/setting, factual/detail consistency, and narrative/style. Examples include duration and simultaneity contradictions, causeless effects, abandoned plot elements, memory/knowledge contradictions, forgotten abilities, world-rule violations, naming/quantity mismatches, and POV/tone inconsistency.
- **Finding:** factual/detail and temporal errors were prominent in the evaluated generations; some consistency errors clustered around the middle and co-occurred across categories.
- **Craft questions:** Can each major event be reconciled with established dates, locations, travel, possessions, injuries, knowledge, rules, and prior decisions? Does a character act on information they have not obtained? Does a later chapter quietly forget an earlier cost or limitation?
- **Do not:** label an intentional reveal, unreliable account, or deliberate ambiguity as a contradiction without checking whether the story later accounts for it.
- **Source:** https://aclanthology.org/2026.findings-acl.410/ ; DOI: https://doi.org/10.18653/v1/2026.findings-acl.410

## 5. Viewpoint, spatial grounding, and emotional experience

**Appel, Markus, W. P. Malecki, Tanja V. Messingschlager, and colleagues. 2025. “I, ChatGPT: linguistic properties and human experiences of human- versus AI-generated stories.” Humanities and Social Sciences Communications 12, article 1892.**

- **Scope:** ChatGPT based on GPT-3.5 and 100 German student authors wrote short stories from comparable prompts; a second study with 380 readers examined story experience.
- **Finding:** in that sample, ChatGPT stories used fewer personal pronouns and fewer descriptions of spatial, temporal, and motion relations, and more positive-emotion words. Readers of the AI stories reported lower narrative transportation; the authors' mediation analysis linked that difference to personal-pronoun use. The study did not find differences in perceived novelty or entertainment.
- **Craft questions:** Can readers follow where bodies and objects are, how time passes, and what changes physically? Is the narration anchored in what the viewpoint character notices, knows, assumes, remembers, and misreads? Does emotional movement emerge from events and decisions rather than generic positive or negative labels?
- **Do not:** increase pronoun counts, sensory detail, or negative emotion mechanically. These are not quotas.
- **Limits:** short German stories, GPT-3.5, and student writers are not representative of professional novels or every genre.
- **Source:** https://www.nature.com/articles/s41599-025-06341-2 ; DOI: https://doi.org/10.1057/s41599-025-06341-2

## 6. Different readers value different qualities

**Marco, Guillermo, Julio Gonzalo, and Víctor Fresno. 2025. “The Reader is the Metric: How Textual Features and Reader Profiles Explain Conflicting Evaluations of AI Creative Writing.” Findings of ACL 2025, 25432–25449.**

- **Scope:** five public datasets with 1,471 stories and 101 annotators, including critics, students, and lay readers.
- **Finding:** reader preferences clustered into different profiles. Surface-focused readers in this dataset tended to prioritize readability and textual richness; holistic readers, more often experts, gave greater weight to thematic development, rhetorical variety, and sentiment dynamics.
- **Craft questions:** Which reader experience does this manuscript promise? Does it need immediate clarity, genre pleasure, thematic complexity, emotional resonance, or a particular balance? Have different reader perspectives been kept distinct rather than collapsed into one generic score?
- **Do not:** assume all readers value the same prose or that one preference profile defines literary quality.
- **Source:** https://aclanthology.org/2025.findings-acl.1304/ ; DOI: https://doi.org/10.18653/v1/2025.findings-acl.1304

## 7. Reader judgments of human- and AI-generated fiction

**Sears, Sydney, and Deena Skolnick Weisberg. 2026. “Bot or not: Can people tell the difference between stories written by a human or by an AI system?” Judgment and Decision Making 21, e21.**

- **Scope:** three pairs of short realistic stories, approximately 1,000 words each. Study 1 included 1,682 adults; Studies 2 and 3 included 905 adults.
- **Finding:** participants in the paired identification studies were not reliably able to distinguish the human-written and AI-generated stories. Labels about authorship also changed some quality and absorption judgments.
- **Craft implication:** a reader's guess about authorship is a poor substitute for evaluating plot, character, emotional effect, coherence, and prose on their own merits.
- **Limits:** only a few short realistic stories were used. The authors call for longer works and other genres. This does not establish that AI-written novels are indistinguishable from human novels or that nobody can recognize a particular text.
- **Source:** https://www.cambridge.org/core/journals/judgment-and-decision-making/article/bot-or-not-can-people-tell-the-difference-between-stories-written-by-a-human-or-by-an-ai-system/45E6DC0BB90AA648654D5AE243F6C667 ; DOI: https://doi.org/10.1017/jdm.2026.10042

## 8. Story-level narrative features: an important preprint

**Russell, Jenna, Rishanth Rajendhran, Chau Minh Pham, Mohit Iyyer, and John Wieting. 2026. “StoryScope: Investigating idiosyncrasies in AI fiction.” arXiv:2604.03136, version 5 (3 August 2026).**

- **Status:** arXiv preprint, not a peer-reviewed conference or journal publication as of this review.
- **Scope:** a parallel corpus of 10,272 prompts, each paired with a human-written story and outputs from five language models, producing 61,608 stories of roughly 5,000 words. The paper extracts 304 features across ten narrative dimensions.
- **Reported findings:** narrative features alone achieved 93.2% macro-F1 in the study's human-versus-AI classification setup. The authors report tendencies in their samples toward over-explained themes, tidy single-track plots, less morally ambiguous protagonist choices, and lower temporal complexity. Model-specific patterns are also reported.
- **Craft questions:** Does a theme emerge through conflict and consequence, or is it repeatedly explained? Does the protagonist face real alternatives with costs? Does the plot develop through more than one causal track when the genre and story require it? Is temporal structure purposeful and legible? Does escalation alter the problem, or merely repeat it?
- **Do not:** engineer moral ambiguity, subplot density, temporal jumps, or twists just because a dataset found differences. Those elements must serve the story.
- **Limits:** preprint status, prompt-conditioned corpus, model and genre coverage, automatic feature extraction, and dataset-specific labels limit generalization. Classification results in that setup are not proof about an individual novel or writer.
- **Source:** https://arxiv.org/abs/2604.03136 ; DOI: https://doi.org/10.48550/arXiv.2604.03136

## 9. Stylometric comparisons of short creative writing

**O’Sullivan, James. 2025. “Stylometric comparisons of human versus AI-generated creative writing.” Humanities and Social Sciences Communications 12, article 1708.**

- **Scope:** a balanced set of short stories responding to predefined prompts, comparing human writing with outputs from GPT-3.5, GPT-4, and Llama 70B. The study used Burrows' Delta and clustering of frequent-word distributions.
- **Finding:** the texts formed distinguishable clusters in that dataset. The AI outputs clustered more tightly by model, while human stories formed broader, more heterogeneous clusters.
- **Craft implication:** avoid generic polish that erases an author's established voice; check whether the manuscript's stylistic choices are deliberate, internally consistent, and suited to its viewpoint and genre.
- **Do not:** use this result as an individual authorship test or a reason to insert artificial quirks, typos, slang, sentence fragments, or random vocabulary changes.
- **Limits:** predefined prompts and short stories constrain the creative scope; the human corpus varied in writing experience and engagement and may not represent professional literary writing. The author cautions against using stylometry for academic-integrity enforcement.
- **Source:** https://www.nature.com/articles/s41599-025-05986-3 ; DOI: https://doi.org/10.1057/s41599-025-05986-3

## 10. AI-polished text and detector limitations

**Saha, Shoumik, and Soheil Feizi. 2025. “Almost AI, Almost Human: The Challenge of Detecting AI-Polished Writing.” Findings of ACL 2025, 25414–25431.**

- **Scope:** twelve text detectors tested on APT-Eval, a 15,000-sample dataset with different degrees of AI polishing.
- **Finding:** detectors often flagged minimally polished human text as AI-generated and struggled to distinguish degrees of AI involvement.
- **Craft implication:** an edit's quality must be judged by whether it improves meaning, voice, clarity, and reader experience, not by a detector score.
- **Do not:** target detector scores, use paraphrasing or “humanizer” recipes, or claim that a score establishes authorship.
- **Source:** https://aclanthology.org/2025.findings-acl.1303/ ; DOI: https://doi.org/10.18653/v1/2025.findings-acl.1303

## 11. Classifier sensitivity to writing style and complexity

**Doughman, Jad, Osama Mohammed Afzal, Hawau Olamide Toyin, Shady Shehata, Preslav Nakov, and Zeerak Talat. 2025. “Exploring the Limitations of Detecting Machine-Generated Text.” Proceedings of COLING 2025, 4274–4281.**

- **Scope:** detector classification tested across varying writing styles and text complexity.
- **Finding:** classifiers were sensitive to stylistic changes and complexity; performance in some settings degraded to chance-level classification.
- **Craft implication:** readable, conventional, formal, unusual, or complex prose should be evaluated in its literary context. There is no single sentence-level pattern that proves authorship.
- **Do not:** distort readability or add arbitrary complexity to influence a classifier.
- **Source:** https://aclanthology.org/2025.coling-main.288/

## 12. Human recognition depends on reader and domain

**Russell, Jenna, Marzena Karpinska, and Mohit Iyyer. 2025. “People who frequently use ChatGPT for writing tasks are accurate and robust detectors of AI-generated text.” Proceedings of ACL 2025, 5342–5373.**

- **Scope:** annotators judged 300 English nonfiction articles generated by or written by people, with paragraph-length explanations.
- **Finding:** frequent ChatGPT users were highly accurate in that specific nonfiction task. Their explanations considered vocabulary alongside formality, originality, and clarity.
- **Craft implication:** reader experience involves more than isolated words. Evaluate specificity, originality of decisions, clarity, and coherence in context.
- **Limits:** this was nonfiction, not a novel-writing study. It does not establish the detection ability of every reader or a universal set of fiction signals.
- **Source:** https://aclanthology.org/2025.acl-long.267/ ; DOI: https://doi.org/10.18653/v1/2025.acl-long.267

## How Story Builder applies this research

### A. Macro-level narrative audit

- **Causal specificity:** identify what makes this story's chain of events depend on its particular character, constraint, setting, relationship, institution, or cost. A name or setting swap should not leave the entire plot unchanged without reason.
- **Meaningful agency:** at consequential decision points, record what the character wants, knows, can do, could do instead, what each option costs, and why the selected action follows.
- **Cumulative consequences:** make sure events alter resources, relationships, knowledge, risk, obligations, physical state, and future options. Do not reset the story to a generic status quo after each scene.
- **Escalation with variation:** pressure may intensify, change form, become personal, expose a false belief, or force a different kind of choice. Repeating the same confrontation at a louder volume is not meaningful development.
- **Moral and thematic texture:** ask whether the story's actual conflicts support trade-offs, competing values, uncertainty, or ambiguity. Do not add artificial grayness or explain the theme after the scene already dramatizes it.
- **Temporal design:** track chronology, duration, simultaneity, memory, flashback, and time jumps. Complexity is useful only when it serves the narrative and remains understandable.
- **Setup/payoff:** identify plants that have no consequence, payoffs without support, and reveals that depend on information never established.

### B. Character and scene audit

- Build character identities from goals, habits, perceptions, speech tactics, knowledge, contradictions, limits, and decisions, not adjectives alone.
- Decide deliberately whether each character is stylized or naturalistic, coherent or fragmented, transparent or opaque, static or dynamic, and closed or open. Do not force the same arc or degree of closure on everyone.
- Compare scenes by function and outcome. Recurring scene patterns are acceptable when power, knowledge, stakes, costs, or meaning changes.
- Give speakers different priorities and tactics. Do not make every character equally witty, eloquent, self-aware, agreeable, or therapeutic.
- Use setting as a constraint and source of perception. Physical location, objects, work, money, bodies, custom, weather, institutions, and geography should matter when the scene makes them matter. Avoid generic sensory inventory.
- Let emotion affect attention, behavior, memory, evasion, bargaining, and choice. Avoid repeated emotion labels or uniform positivity when the actual scene does not support them.

### C. Micro-level prose audit

- Review repeated syntax, paragraph shapes, transitions, rhetorical pivots, stock phrases, generic metaphors, vague intensifiers, inflated significance, and explanatory restatements.
- Check whether dialogue is over-polished into a sequence of quotable speeches, or whether all voices share one rhythm and strategy.
- Check POV control, physical blocking, temporal relations, and whether the narration knows more than the viewpoint permits.
- Keep distinctive phrases, motifs, repeated words, and formal patterns when they have a clear narrative or stylistic purpose.
- Never use a banned-word list mechanically. No single word, punctuation mark, paragraph length, or stylistic feature establishes AI authorship.

### D. Long-form review

When the available scope allows, compare opening, early middle, central middle, late middle, and ending. Look for repeated functions, recycled emotional beats, recap replacing development, abandoned setups, unearned closure, forgotten rules, and late chapters that no longer change the story's state. The 40–60% region appears in some research datasets as a concentration of quality or consistency errors; use it as a sensible checkpoint, not a universal threshold. Continue checking the full manuscript.

Use a scene-function ledger when useful:

| Unit | Immediate want | Tactic | New information | Decision/resistance | State change | Cost/open consequence |
|---|---|---|---|---|---|---|

### E. Editorial procedure

1. Diagnose with actual evidence from the supplied material. Identify the passage, scene, chapter, or arc.
2. State the craft mechanism and reader-facing effect. Do not label the passage “AI-written” or “AI-sounding” as a substitute for analysis.
3. Identify what must be preserved: voice, genre pleasure, ambiguity, motif, rhythm, character feature, or deliberate structure.
4. Fix the problem at the level where it originates. A plot pattern is not fixed by changing adjectives; a weak sentence does not require rebuilding an arc.
5. Use the least invasive correction that genuinely solves the problem. Confirm author intent before changing unusual or ambiguous material.
6. Check changes against adjacent scenes, character knowledge, evidence, chronology, rules, setups, payoffs, and all available downstream chapters.
7. Record what was changed, what remains unresolved, and what was not inspected.

### F. Explicit boundary

Do not create or apply detector-evasion tactics, authorship-concealment claims, AI-probability scores, or promises that readers or detectors cannot identify AI involvement. Do not recommend random typos, artificial quirks, arbitrary sentence variation, fake personal anecdotes, or “humanizer” transformations. Story Builder's standard is better fiction: specificity, causality, character agency, voice, immersion, coherence, and meaningful consequence.
