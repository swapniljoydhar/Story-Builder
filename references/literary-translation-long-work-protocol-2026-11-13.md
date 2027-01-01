# Long literary translation protocol

Use for books, serials or other substantial works. It is a planning and editorial protocol, not an executable pipeline or authorization to use another model, provider, agent or service.

## 1. Source map and translation passport

Record the source edition, target edition (if one exists), language pair, genre, audience, locale, source format, text boundaries and assigned scope. Map chapters/scenes, narrators, viewpoint changes, chronology, character knowledge, relationships, forms of address, meaningful repetition, poetry/drama, wordplay, cultural references and markup constraints.

Keep a short versioned brief for voice, viewpoint, register, rhythm, names, terminology and intentional ambiguity. A term entry is sense-based, not a blind string replacement. Each important decision records the source meaning, target choice, evidence location, status, rationale, alternatives and affected occurrences where useful. The original remains authoritative when a passport or summary conflicts with it.

## 2. Pilot before scaling

Translate representative passages that expose different voices and difficulties: narration, dialogue, a turning-point scene, idiom/wordplay and recurring terminology. Read the result against the source and as target-language prose. Revise the brief from observed problems. A successful pilot calibrates the process; it does not prove the quality of the whole book.

## 3. Passage handoff

For each passage provide:
- stable passage ID and exact source text;
- preceding/following source context marked read-only and excluded from output;
- relevant speaker, POV, voice and chronology facts with source anchors;
- applicable sense-based glossary/passport entries and their status;
- accepted preceding translation only when needed for continuity;
- current unresolved readings and formatting constraints.

After translation, return the passage plus separate proposals for new terms, aliases, voice decisions and unresolved readings. Never embed process notes in the literary text. Reconcile proposed changes against source context before accepting them.

## 4. Coverage, checkpoints and resumption

Maintain a list of actual source passage IDs, output IDs, source/target versions, brief/glossary version, completion state and unresolved decisions. Use `done`, `partial`, `not_run` and `not_applicable` accurately. Keep stage states distinct: translated, reviewed, adjudicated, corrected, reread, assembled and rendered are different accomplishments.

Resume from missing or outdated work. Do not repeat a completed passage merely because a later chapter is being translated. If a glossary decision changes, locate occurrences by sense and inspect only affected passages and their boundaries. Do not invalidate unrelated chunks by global string replacement.

## 5. Review and assembly

First compare against the original for omissions, additions, agents, event order, negation, modality, names, viewpoint, references and plot-bearing repetition. Then read connected target-language prose for voice, rhythm, register, syntax and scene flow. Review evidence and target-language quality separately; fluency cannot average away a meaning error.

Adjudicate substantive findings. For a local defect, apply an accepted local replacement, then reread the complete modified passage and boundaries. Assemble in reading order and verify chapter boundaries, recurring terms, character voice and forms of address across the requested scope. Keep material uncertainty open.

## 6. Corpus-informed comparison without score worship

Corpus-based translation research can help compare repeated patterns across aligned passages, especially lexical density, distribution of content words, treatment of culture-loaded terms and readability. These are descriptive indicators. They do not independently establish fidelity, literary quality or which translation is best.

When the source and two or more candidate translations are available:

1. Align comparable passages and record the actual corpus size and selection method.
2. Examine recurring patterns rather than isolated word counts: sentence expansion or compression, explicit versus implicit reference, terminology choices, cultural explanation, register, and distribution of content-bearing words.
3. Inspect important examples in context against the source. An aggregate difference may be caused by genre, narrator, scene type or passage selection.
4. Separate source fidelity, target-language naturalness, stylistic consistency and reader accessibility. Do not average a serious mistranslation away with good fluency.
5. Record whether a rendering preserves or changes agency, emphasis, pacing, ambiguity, characterization and narrative voice.
6. Treat any readability formula or lexical-density metric as a limited proxy. It cannot determine whether complexity is intentional or appropriate for the target readership.

**Research lead:** “A Corpus-Based Study on the Translation Style of the Web Novel ‘A Record of a Mortal's Journey to Immortality’” compares English translations and discusses lexical density, content-word distribution, culture-loaded terms and readability. Its publicly accessible abstract provides the direction of analysis; do not attribute a numerical advantage or a definitive quality verdict without consulting the full results and corpus design. [Article record](https://elibrary.erytis.com/index.php/llcs/article/view/702).

## 7. Review independence and stopping

Stop when the requested scope is closed. Additional full passes require a concrete remaining risk. A second role or prompt using the same model is self-review, not independent review. State whether a qualified bilingual human reviewer actually participated.

## 8. Delivery record

Report the source and target coverage, actual passages handled, versions of the brief/glossary, reviewer role(s), decisions applied, unresolved readings, assembly/render state and limitations. Do not claim EPUB validation, reader testing or TTS quality from text-only review.
