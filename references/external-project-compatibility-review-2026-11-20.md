# External project and research fit review: graphify-novel and ForePLay

Reviewed: 20 November 2026. This is a read-only source review for Story Builder integration decisions. It does not import third-party code, data, model weights, prompts, executables, commands or dependencies.

## 1. Anshler/graphify-novel

Sources inspected:

- Repository: https://github.com/Anshler/graphify-novel
- `README.md`, branch `master`: https://github.com/Anshler/graphify-novel/blob/master/README.md
- `SKILL.md`, branch `master`: https://github.com/Anshler/graphify-novel/blob/master/SKILL.md
- `LICENSE`: https://github.com/Anshler/graphify-novel/blob/master/LICENSE

The project is a novel-oriented command workflow for initializing a story bible from a premise or chapter set, reviewing a draft against that bible, applying approved state updates, listing open threads and querying connections across a manuscript. It separates the `bible/` state files from the generated `graphify-out/` relationship graph.

### It does not replace Graphify

The repository explicitly says that graphify-novel uses Graphify underneath. Its `SKILL.md` makes Graphify a prerequisite and requires the `/graphify` command to build/update the relationship graph. If Graphify is missing, its instructions offer a separate installation step (`pip install graphifyy && graphify install`) after user approval. It therefore wraps and coordinates Graphify; it is not a replacement for Graphify.

### Integration risks for Story Builder

- Its existing-project migration notes say an existing bible/story-tracking structure is not compatible and should be moved out before the new structure is initialized. That is a poor fit for Story Builder's source-anchored project records and would create avoidable migration work.
- Its workflow expects a coding assistant with project-folder/terminal access, command execution, file writes and Graphify. Story Builder 0.5.23 is a skills-and-references package with no declared CLI, shell executor, Graphify runtime, database, file watcher or external integration.
- Its `init --from-chapters` flow asks for batched chapter processing and writes bible files; its `update` command rebuilds the graph. Importing those commands as though Story Builder could execute them would overstate the host capabilities.
- Its bible schemas are useful as an example, but duplicating them beside Story Builder's canon, factual-evidence, timeline, character-knowledge and open-thread records would create competing authorities.

### Useful ideas and decision

The useful conceptual ideas are a visible review/commit distinction, a compact current-state view, and a separation between current entity state and the relationships that connect events and chapters. Story Builder already has corresponding structures: explicit source authority, author-approved records, a source-anchored narrative knowledge map, typed directed relationships, staged refresh, stale-state protection and a separate author-authorized persistence workflow.

**Decision: do not bundle graphify-novel as a dependency or replace Story Builder's existing map with it.** Do not install Graphify, run `npx skills add`, run `pip`, execute `/graphify`, or migrate any project folder. Preserve Story Builder's current architecture. The review/commit concept is consistent with existing author-authority and persistence rules, so it does not justify a second approval gate or a duplicate workflow.

The repository's top-level `LICENSE` identifies MIT terms. That does not grant permission to import the separately required Graphify dependency, and Story Builder does not copy the graphify-novel implementation or prompts.

## 2. NASK-NLP/ForePLay and arXiv:2412.17533

Sources inspected:

- Repository: https://github.com/NASK-NLP/ForePLay
- Repository README: https://github.com/NASK-NLP/ForePLay/blob/main/README.md
- Repository license: https://github.com/NASK-NLP/ForePLay/blob/main/license.txt
- Paper preprint: https://arxiv.org/abs/2412.17533
- Published paper: https://aclanthology.org/2025.acl-long.120/
- Published PDF: https://aclanthology.org/2025.acl-long.120.pdf

### What the paper studies

Kołos, Lorenc, Wiśnios and Karlińska, “Behind Closed Words: Creating and Investigating the forePLay Annotated Dataset for Polish Erotic Discourse,” was published in the Proceedings of ACL 2025, Long Papers, pages 2416–2432. It presents an annotated Polish-language corpus for classifying erotic discourse and closely related categories. It is a content-classification study, not a proofreader, AI-authorship detector, hidden-text scanner, Unicode inspector, grammar checker, or general literary-quality benchmark.

The paper reports 24,768 sentences and 342,546 tokens from user-generated fiction and Polish literary works, including translations. It reports 905 unique text units and notes the corpus includes LGBTQ+ literature. The repository README separately reports 24,583 sentences. This count discrepancy should be retained as a source discrepancy rather than silently reconciled; use the paper's published dataset count when describing the paper.

The annotation uses five mutually exclusive labels:

- `erotic`;
- `ambiguous`;
- `violence-related`;
- `socially unacceptable`;
- `neutral`.

Six annotators (three women and three men) participated. Each sentence was independently assessed by three annotators; majority vote determined the label. When all three labels differed, a superannotator resolved the case. The paper reports 830 such cases, about 3.35% of the corpus.

The distribution is strongly imbalanced: 16,878 neutral (68.14%), 6,361 erotic (25.68%), 1,344 ambiguous (5.43%), 116 socially unacceptable (0.47%), and 69 violence-related (0.28%). The rarest categories consequently have much less training/evaluation material than neutral and erotic content.

The annotation guidelines distinguish explicit sexual activity from references that are not erotic by themselves. Accepted kissing or holding hands, general psychology, and mentions of sexuality do not automatically make a sentence erotic. Context-dependent cases are marked ambiguous. Consensual BDSM is not treated as sexual violence; the violence category concerns non-consensual sexual harassment or rape. The full taxonomy should be read from the paper rather than reduced to keyword matching.

### Dataset construction and experimental findings

The authors describe the sentences as sampled from online fiction repositories and published Polish literature. They preserve colloquial and non-standard language rather than treating every grammatical irregularity as noise. The paper notes sentence segmentation problems in web fiction, especially where punctuation is missing or non-standard.

The study tests several classification settings, from a binary neutral/erotic distinction to a five-way setting. Models include Polish-focused encoders (HerBERT and Polish RoBERTa), Polish-language LLMs in the PLLuM family, Bielik, and multilingual/general models including GPT-4o, Llama 3.1, Command-R and Mixtral.

The headline results depend heavily on task complexity. The binary neutral-versus-erotic task reaches macro-F1 around 0.94 for strong Polish-focused models; the more complex three- and four-class settings are around 0.70–0.75; the five-class setting falls to roughly 0.63–0.71. The paper also reports a supervised fine-tuned PLLuM-Mistral-12B result up to 0.946 macro-F1 in its strongest setup. These figures are dataset/task-specific and should not be compared as if they measured writing quality. The authors report that Polish-specialized models generally outperform multilingual models on this Polish classification task.

As categories are split more finely, error trade-offs change. The paper reports lower Type I error rates in more complex settings but increased Type II error, illustrating that a content classifier's false-positive/false-negative balance depends on the selected taxonomy and threshold. Some general LLM runs also produce refusals or outputs that cannot be mapped to a label; Llama 3.1 8B-Instruct has many more such outputs than GPT-4o in the reported experiment. Refusal behavior therefore affects apparent task performance.

### Limitations relevant to Story Builder

1. **Language and domain:** the corpus is Polish. It cannot validate English, Bangla, Japanese, Korean or general multilingual proofreading without separately established cross-lingual evidence.
2. **Narrow label target:** its subject is erotic-discourse classification. The labels do not cover spelling, grammar, punctuation, continuity, character voice, hidden instructions or Unicode integrity.
3. **Sentence-level context:** the paper's annotation process presents sentences in isolation. This is a serious constraint for context-dependent literary meaning and ambiguous passages.
4. **Class imbalance:** violence-related and socially unacceptable categories make up well under one percent each. Aggregate accuracy or macro scores cannot erase the small number of examples in those categories.
5. **Sampling and representation:** the sources are a defined set of online fiction and literary texts, not a representative sample of all Polish fiction or all readers' judgments.
6. **Quality is out of scope:** the paper's annotation guidelines explicitly say text quality or correctness is not being assessed. The dataset must not be presented as a grammar or style checker.
7. **Release is partial:** repository Release 1.0 exposes 3,704 samples (2,728 erotic and 976 ambiguous), not the whole five-class corpus. The README says the other categories were not released for ethical reasons.
8. **Rights:** the repository's `license.txt` is CC BY-NC-ND 4.0. It is non-commercial and does not permit sharing adapted material under that license. Do not copy the corpus into Story Builder, transform it into training data, or bundle it as a plugin resource. Any contemplated use needs a separate rights and purpose review.
9. **Sensitive material:** the repository warns that the data includes erotic and potentially sensitive material and recommends adult research users. A general writing assistant should not silently pull this corpus into routine proofreading.

### Integration decision

**Decision: do not add the ForePLay corpus or classifier to Story Builder's proofreading pipeline.** It is not an AI-proofing tool, and its language, classification goal, context limits, class imbalance, partial release, sensitive content and license do not fit that role.

The paper is retained as a reviewed research reference because it demonstrates careful annotation of a narrow, subjective content category and exposes important design concerns: annotator disagreement, ambiguous cases, class imbalance, context loss and error trade-offs. Those lessons may inform a separately requested Polish erotic-content moderation feature in a future product with an explicit language/content scope, rights review and real classifier implementation. They do not justify adding an erotic-content classifier to the current general narrative workflow.

## 3. Combined decision

- Graphify-novel: **evaluated, not installed or bundled**. It depends on Graphify and expects a different filesystem workflow. Story Builder keeps its own source-anchored knowledge-map architecture.
- ForePLay: **paper evaluated, dataset/model not imported**. It is a Polish erotic-discourse classifier resource, not a general proofreader or hidden-text detector.
- Unicode/invisible-text checking: **added as a source-integrity protocol and manual regression specification**, subject to actual host/parser visibility. It is independent of both external projects.

## 4. Research references

- Kołos, Anna, Katarzyna Lorenc, Emilia Wiśnios, and Agnieszka Karlińska. 2025. “Behind Closed Words: Creating and Investigating the forePLay Annotated Dataset for Polish Erotic Discourse.” *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, 2416–2432. https://aclanthology.org/2025.acl-long.120/
- Anshler. `graphify-novel` repository and `SKILL.md`. https://github.com/Anshler/graphify-novel
- NASK-NLP. `ForePLay` repository and license. https://github.com/NASK-NLP/ForePLay
- Unicode Consortium. UAX #9, UAX #15 and UTS #39. https://www.unicode.org/reports/tr9/ ; https://www.unicode.org/reports/tr15/ ; https://www.unicode.org/reports/tr39/
