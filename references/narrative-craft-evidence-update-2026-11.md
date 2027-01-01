# Narrative craft research update: November 2026

This update supplements `narrative-craft-research.md`. It adds recent long-form, web-novel, narrative-space, psychological-depth and creativity findings. It is an editorial evidence note, not an authorship detector or a guide to concealing AI involvement.

## 1. Stateful scene-by-scene consistency control

**Li, Jindong, Yang Yang, Zihao Liu, Yutao Yue, and Menglin Yang. 2026. “ConWriter: Transition-Constrained Stateful Long-Form Story Generation with Lightweight Neuro-Symbolic Consistency Control.” Findings of EMNLP 2026, 7515–7532.**

- **Scope and method:** a training-free long-form generation framework that writes incrementally at scene level. It uses static story requirements, dynamic narrative memory, symbolic state reasoning and uncertainty-aware risk signals. It checks whether new scenes satisfy required narrative transitions, then prioritizes validation and localized repair. The authors evaluate across generation, continuation, expansion and completion tasks, several target lengths and multiple base models.
- **Reported result:** ConWriter matches or improves on direct generation and outperforms the evaluated training-free DOME baseline on narrative consistency under the paper's benchmark protocol.
- **Story Builder application:** keep a compact live story state. Before a new scene, identify the relevant preconditions; after it, record the changed facts, knowledge, time, location, resources, injuries, relationships, unresolved obligations and open threads. Check that the scene's exit state can lead into the next scene.
- **Limit:** this is a generation framework evaluated on specific benchmarks and models. It does not prove that a particular ledger will improve every manuscript or replace literary judgment.
- **Source:** https://aclanthology.org/2026.findings-emnlp.359/ ; DOI: https://doi.org/10.18653/2026.findings-emnlp.359

## 2. Setting as action, not atmosphere alone

**Rohrbacher, Katrin, Björn Nieth, Emmanuelle Salin, Bjoern Eskofier, and Michaela Mahlberg. 2026. “How LLMs Build Fictional Worlds: Setting and Narrative Space in AI-Generated Creative Storytelling.” Proceedings of EMNLP 2026, 41362–41384.**

- **Scope and method:** compares 1,000 generated stories per model from GPT-4.1, Llama 3.3, Mistral 3.2 and Gemma 3, in English and German, with human-authored fiction from Project Gutenberg. The study classifies narrative space as action, perceived, visual, descriptive or absent.
- **Reported result:** in this corpus, human fiction more often used action space, where characters interact with and move through their surroundings. The tested LLMs overproduced perceived space, emphasizing atmosphere and affect. The study reports that the pattern persisted across narrative time, with model- and language-specific variation.
- **Story Builder application:** where a scene needs physical grounding, ask what the room, object, route, weather, institution or body lets the character do, prevents them from doing, exposes, conceals or changes. Make setting alter action when that is part of the scene's purpose.
- **Do not:** add movement, sensory description or location detail as a quota. Quiet interior scenes and atmosphere-led passages may be exactly right for their purpose.
- **Limits:** the study measures selected kinds of narrative space in a bounded corpus and compares those samples with Project Gutenberg. It does not establish a universal defect in AI fiction or a rule for every genre.
- **Source:** https://aclanthology.org/2026.emnlp-main.1815/ ; DOI: https://doi.org/10.18653/2026.emnlp-main.1815

## 3. Long-form web-novel evaluation

**Lin, Liangtao, Jun Zheng, and Haidong Wang. 2026. “WebNovelBench: Placing LLM Novelists on the Web Novel Distribution.” Findings of EACL 2026, 1828–1847.**

- **Scope and method:** a benchmark based on more than 4,000 Chinese web novels. It frames evaluation as synopsis-to-story generation and uses an eight-dimension narrative-quality framework with an LLM-as-judge evaluator. The authors test 24 models and map scores against human-authored works.
- **Reported contribution:** the benchmark differentiates evaluated human-written masterpieces, popular web novels and LLM-generated works in its dataset and setup.
- **Story Builder application:** long-form and serialized fiction should be assessed across the whole work, not only by a fluent opening or a polished sample. Check whether the narrative's promises, character arcs, plot progression, emotional movement and continuity continue to work across installments.
- **Limits:** the corpus is Chinese web fiction, generation is synopsis-to-story, and the evaluator uses an LLM judge. Its rankings are not universal measures of quality or direct judgments of an individual English-language novel.
- **Source:** https://aclanthology.org/2026.findings-eacl.94/ ; DOI: https://doi.org/10.18653/v1/2026.findings-eacl.94

## 4. Semantic divergence and creative exploration

**Bellemare-Pepin, Antoine, François Lespinasse, Philipp Thölke, Yann Harel, Kory Mathewson, Jay A. Olson, Yoshua Bengio, and colleagues. 2026. “Divergent Creativity in Humans and Large Language Models.” Scientific Reports 16, article 1279.**

- **Scope and method:** compares language models with a dataset of 100,000 human participants on the Divergent Association Task and on creative-writing tasks including haiku, story synopses and flash fiction. The study also varies prompt strategies and temperature.
- **Reported result:** some tested models approach average human performance on selected semantic-divergence measures, but the more creative portion of the human sample remains stronger on average. Prompt strategy and temperature changed semantic-divergence results for several models.
- **Story Builder application:** during ideation, explore genuinely different causal possibilities before committing. Test ideas for story fit, character agency, plausibility, emotional effect and consequences. A remote association is only raw material; the finished story still needs coherence and purpose.
- **Do not:** equate semantic distance with originality, literary value or novel-level distinctiveness. Do not add unrelated objects, images, twists or subplots simply to make a plot seem unusual.
- **Limits:** the writing tasks are short forms and the measured dimension is semantic divergence, not the full range of literary creativity. Model results are version- and prompt-dependent.
- **Source:** https://www.nature.com/articles/s41598-025-25157-3 ; DOI: https://doi.org/10.1038/s41598-025-25157-3

## 5. Psychological depth is a reader-facing question

**Harel-Canada, Fabrice Y., Hanyu Zhou, Sreya Muppalla, Zeynep Senahan Yildiz, Miryung Kim, Amit Sahai, and Nanyun Peng. 2024. “Measuring Psychological Depth in Language Models.” EMNLP 2024, 17162–17196.**

- **Contribution:** introduces the Psychological Depth Scale, a literary-theory-informed framework for evaluating story qualities associated with emotion, empathy and engagement. Human ratings reached 0.72 Krippendorff's alpha in the reported validation. Automated ratings showed only moderate agreement with human judgment in the reported GPT-4o setup; the paper also found that some GPT-4 stories equalled or exceeded highly rated Reddit stories on its comparisons.
- **Story Builder application:** ask whether a character's inner life changes what they notice, misread, remember, conceal, choose, risk or refuse. Ask whether the reader has a reason to care about the consequences. Do not substitute a trait list or emotion label for psychological cause and behavior.
- **Do not:** treat psychological complexity as mandatory for every character. Static, opaque, stylized, simple or unresolved characterization may be deliberate and effective.
- **Source:** https://aclanthology.org/2024.emnlp-main.953/ ; DOI: https://doi.org/10.18653/v1/2024.emnlp-main.953

## 6. Generation and AI editing are not the same research condition

**Shan, Zhengyang, Yukyung Lee, and Sophie Hao. 2026. “AI Writers Have a Consistent Stylometric Footprint, but AI Editors Do Not.” EMNLP 2026, 39352–39376.**

- **Scope:** evaluates stylometric differences across eight LLMs and five domains, distinguishing generated text from AI-edited human source text.
- **Reported result:** the authors find that generation and editing show different aggregate statistical patterns in their dataset. The paper argues that “AI text” is not one uniform category.
- **Story Builder application:** do not assume that text with AI assistance has one fixed stylistic profile. Judge each passage against its actual narrative purpose, source voice, clarity and reader effect.
- **Boundary:** this study is about stylometric classification. Story Builder does not turn its features into an editing target, a detector-avoidance checklist or a promise about how a text will be classified.
- **Source:** https://aclanthology.org/2026.emnlp-main.1725/ ; DOI: https://doi.org/10.18653/2026.emnlp-main.1725

## Cross-study reading

These studies measure different things: plot-element recurrence, semantic divergence, narrative-space distribution, psychological depth, long-form consistency, reader judgments and stylometric classification. Their datasets include different languages, genres, model generations, human comparison groups and text lengths. A result about 1,000-word short stories or synopsis-to-story generation cannot be treated as a law of commercial novels. A corpus-level statistical distinction does not establish the authorship of one passage. A reader's ability to guess authorship is also different from a story's quality or its ability to immerse a reader.

Use the evidence to ask better craft questions. Do not use it to disguise AI involvement, reverse-engineer detectors or claim that a text is undetectable. The full research notes in `narrative-craft-research.md` remain the broader evidence base; this file records the additional literature reviewed on 11 November 2026.
