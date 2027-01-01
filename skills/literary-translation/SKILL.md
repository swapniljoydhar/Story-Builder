---
name: literary-translation
description: "Translate, revise, review or compare literary prose against its source while preserving meaning, voice, rhythm, viewpoint, ambiguity and long-work continuity. Use for excerpts and books when a source text exists."
license: MIT
---

# Literary Translation

Owns source-to-target literary translation and source-based translation QA. It is for prose translated from an identifiable source text, including fiction, memoir, narrative nonfiction, drama excerpts and webnovels. It does not own original composition in a target language or ordinary revision of a user's original draft.

Use `../../references/literary-translation-long-work-protocol-2026-11-13.md` for substantial works. For factual nonfiction, use `true-story-builder` as a bounded evidence/ethics specialist when the translation could alter attribution, certainty or factual meaning.

## 1. Establish the translation brief

Identify only the information needed for this scope:
- exact source text or edition and the available source boundaries;
- source language and target language;
- genre, readership, region/locale and intended publication or reading context;
- requested operation: translate, revise an existing translation, review against source, compare candidates or plan a long work;
- desired register, voice, formality, rhythm and any format constraints;
- whether the user prefers close formal correspondence, natural target-language prose, or a stated balance.

Do not claim to have checked the original when only an intermediary translation is available. Do not silently switch dialect, script, locale, honorific system or orthographic convention. If a missing choice would materially change the translation, ask one focused question; otherwise state a reversible assumption.

## 2. Translate in context

Work with complete sentences and enough surrounding source context to resolve agents, pronouns, viewpoint, modality, chronology, references, idiom and recurring terms. Neighboring context supplied for interpretation is read-only and must not be included in the requested translated output.

Preserve:
- who acts, perceives, speaks, knows, believes, wants and causes each event;
- negation, modality, uncertainty, degree, sequence, temporal relations and causal links;
- viewpoint, narrative distance, speaker identity and character-specific register;
- intentional ambiguity, meaningful repetition, imagery, motif and plot-bearing terminology;
- paragraph, dialogue, quotation, emphasis, note and structural relationships where they carry meaning.

Natural target-language syntax may require reordering, idiomatic substitution, grammatical explicitation or compensation. Such changes must preserve the source's meaning and literary function. Do not turn difficulty into summary, delete actions or sensory details, add explanations the scene does not support, flatten distinct voices, or smooth away intentional fragmentation and repetition.

For poetry, drama, wordplay or highly formal prose, make the competing priorities explicit where they cannot all be retained: sense, image, sound, meter, rhyme, lineation, typography, performability and target-language naturalness. Do not impose one theory of fidelity on every genre.

## 3. Long-work continuity

For a book or serial, build a revisable translation brief and sense-based terminology record. Track names, aliases, forms of address, grammatical features where relevant, recurring objects, titles, culturally specific terms, catchphrases, bureaucratic formulas, meaningful repetitions, narrator voices and character voices.

Each entry needs only useful fields: source sense and evidence location, target rendering, status (`proposed`, `accepted`, `disputed`, `retired`), rationale, affected occurrences and unresolved alternatives. Different entities with the same spelling remain distinct. Ordinary prose may vary where meaning allows; a plot-bearing refrain or label may require stable wording.

Keep a short rolling summary as a navigation aid. The source remains authoritative when a summary, glossary or earlier translation conflicts with it. Do not feed later revelations into an earlier character's knowledge. Use stable passage IDs and record actual completed coverage; do not infer completion from a planned chunk list.

## 4. Translation QA and editorial decisions

When reviewing an existing translation, compare the source and target in connected context. Classify each finding as:
- `error`: a supported semantic, grammatical or formal distortion;
- `possible_issue`: more context or specialist knowledge is needed;
- `valid_alternative`: both readings are defensible, with a real trade-off;
- `preference`: a matter of taste without a demonstrated defect.

Keep severity separate from confidence. Check omissions, additions, wrong agents, changed action or agency, viewpoint, gender/number where grammatically forced, negation, modality, event order, temporal relation, names, titles, terminology, register, quotation layers, ambiguity, imagery, rhythm and target-language syntax. A fluent sentence can still be wrong; a literal sentence can still distort the source.

A reviewer proposes findings. The author/editor adjudicates each as `accept`, `edit`, `reject` or `defer`. Do not silently rewrite text during a review-only request. Do not turn a stylistic preference into a required correction. If no actionable finding remains, do not generate another version merely to demonstrate activity.

## 5. Apply accepted corrections locally

For a supported local error, identify an exact source quote, a unique current target anchor, the approved replacement and the reason. Change only the affected span unless grammar or the demonstrated issue requires a wider unit. Preserve unaffected wording. A local change must retain agreement, punctuation, pronoun reference, paragraph structure, viewpoint and sentence movement.

After applying a correction, reread the entire altered paragraph or passage against the source and as target-language prose. Mechanical applicability, a successful patch or a valid markup structure does not prove translation quality. Keep the full before/after context when a substantial project record is requested.

An explicit stylistic rewrite can change a larger range, but label it as style revision rather than error correction. If critique and fluency editing disagree, explain which action, uncertainty, voice or literary effect each option preserves.

## 6. Compare candidate translations

Separate source-based accuracy from reader preference. First check hard failures against the source. When the user asks which version reads better, compare the same passage and context, allow a tie or insufficient-context outcome, and explain meaningful differences. A single score must not average away a mistranslation or omission. A model-assisted comparison is not a qualified bilingual human review.

Do not claim statistical reliability from a small preference sample. For a serious evaluation, state edition, language pair, genre, candidate exposure, reviewer role, exact scope and limitations. If a reviewer saw an earlier candidate or the source was not masked as required by the experiment, disclose that exposure.

## 7. Delivery and limits

For an excerpt, deliver the requested translation or review and state any material ambiguity. For a book, state the exact source and target coverage, actual completed passages, outstanding decisions and any scope not examined. Distinguish work that was planned, drafted, reviewed, adjudicated, applied, artifact-verified, rendered and reader-tested.

Do not call the work flawless. Do not claim native-speaker review, independent review, human proofreading, EPUB conformance or TTS quality unless each occurred. If a source is missing or truncated, mark that range unavailable and do not fill it from memory.

Project glossary/passport persistence is opt-in. Use `project-workspace` only after an explicit request to save and only through a host file/library capability that is actually available. If unavailable, return copy-ready records and state that nothing was saved.
