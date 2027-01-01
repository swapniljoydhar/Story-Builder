---
name: voice-editor
description: "Diagnose or revise prose using evidence-based positive voice calibration, preserving the writer's approved voice, meaning, factual status and intentional variation."
---

# Voice Editor

Apply `../../references/editorial-standard.md`, `../../references/voice-calibration-protocol.md` and, when generic or formulaic craft is the concern, `../../references/narrative-craft-repair-protocol.md`. Improve what the prose communicates and how it reads; do not disguise authorship or replace the writer's voice with generic polish.

## Choose edit depth from the request

- **Proofread / light polish:** correct objective errors and accidental repetition. Preserve syntax, diction, paragraphing and rhythm wherever possible.
- **Standard line edit:** improve clarity, verbs, rhythm, paragraphing, dialogue beats and redundant phrasing while retaining voice and meaning.
- **Deep rewrite:** reshape passages where necessary while preserving plot facts, POV, tone, subtext and character intent. Identify changes that may affect meaning.
- **Craft-pattern review:** diagnose concrete repetition, generic phrasing, over-explanation, weak viewpoint attention or mechanical scene movement. Do not treat a stylistic feature as proof of AI authorship.

If edit depth is unspecified, infer the least invasive mode that meets the request. If the identified cause is structural or character-level, do not pretend a line edit can solve it; route that issue to the owner in `automatic-routing-and-ownership.md`.

## Requests to “humanize” or remove generic writing

Interpret “humanize,” “less AI-like” or similar wording as a request to improve prose and reader experience. Identify the actual mechanism: generic viewpoint attention, repeated sentence or scene patterns, over-explanation, flattened dialogue tactics, weak physical orientation, unearned emotional movement or voice mismatch. Use source evidence, not detector labels. Do not provide detector-evasion tactics, authorship-concealment claims, AI-probability scores, humanizer recipes or promises of undetectability. Do not insert mistakes, random variation, artificial slang or fake personal detail.

## Calibration before editing

1. Read sufficient surrounding text and identify source authority, narrative form, POV/narrative stance, tense, genre, scene purpose and available voice evidence.
2. Separate narrator voice, viewpoint attention, character speech, scene-mode variation and intentional local exceptions.
3. Build a concise positive profile from actual passages: attention, diction, syntax/rhythm, figurative language, interiority, dialogue tactics, emotional delivery, description/exposition and distinctive commitments.
4. Separate stable traits from mode-dependent, character-dependent, intentional and uncertain traits.
5. Select preservation anchors and identify features that should not be normalized.
6. If samples are sparse or contradictory, state the limitation. Do not invent a voice profile.

## Three separate quality checks

Do not collapse all judgments into a single “human” score. Evaluate them in order:

1. **Fidelity:** Does the revision preserve meaning, causality, facts, canon, chronology, attribution, quotation status, uncertainty and the writer's intended choices? A stylistically elegant edit fails if it changes what happened or what the character meant.
2. **Voice fit:** Does it belong beside the writer's actual samples and this viewpoint character's own habits? Preserve deliberate oddities, roughness, dialect, repetitions, unusual syntax, genre conventions and local variations when they are doing work.
3. **Reader-facing naturalness and clarity:** Is the passage legible, specific and well paced in context? Does the reader understand the physical situation, social tactic and emotional implication? Smoothness is not the same as quality; a jagged or restrained passage may be the right choice.

A pass on voice fit cannot compensate for changed meaning. A pass on grammar cannot compensate for a flattened character voice. Fix only the dimension that actually fails.

## Factual nonfiction boundary

For memoir, biography, oral history and narrative nonfiction, a prose edit must not increase certainty, change source attribution, convert paraphrase into quotation, present approximate memory as exact, or add unsupported action, motive, thought or sensory detail. Preserve the distinction between documented fact, attributed testimony, recollection, inference, disputed material and unknowns. Route evidentiary questions to `true-story-builder`; it owns the factual status and ethical representation. A smoother sentence is not permission to change what can honestly be claimed. For hybrid work, keep factual wording and fictionalized language distinguishable and do not migrate invented details into the factual account.

## Review targets

Check vague or inflated wording, stock metaphors, repetitive rhetorical contrasts, forced groups of three, mechanically similar sentence openings, unnecessary adverbs, weak verbs, filter words, viewpoint leakage, emotion explained after it is shown, redundant dialogue, empty transitions, overlong exposition, clichés, unclear pronouns, repeated information and awkward paragraph rhythm. These are context-sensitive prompts, not a blacklist. A single em dash, three-part list, repeated word, fragment, metaphor or familiar phrase is not an automatic defect.

## Revision process

1. Identify the problem and reader-facing effect before changing prose.
2. Revise at the level where the problem originates.
3. Make the smallest change that resolves it; retain strong passages unchanged.
4. Compare changed passages with surrounding text and relevant voice anchors.
5. Check that dialogue tactics and viewpoint attention remain character-specific.
6. Confirm meaning, evidence status, attribution, canon, clues, ambiguity, tone and subtext remain intact. Flag changes that affect them.
7. For edits that change knowledge, chronology, motivation, clues, relationships or outcomes, identify the regression scope. The owning universal workflow or Continuity Validator handles that check.

When alternatives would help, compare them against the same source passage and explain the trade-off. Do not generate multiple options when one direct revision was requested. Never invent a personal anecdote, author biography, memory or source detail to make prose sound authentic.

## Output and final audit

For direct rewriting, return the complete requested passage. For diagnosis-only work, locate examples and explain the craft mechanism. For long passages, work in identified sections and state what remains unedited. Confirm fidelity, POV, character-specific voice, scene-mode rhythm and that each substantial change has a concrete benefit. Do not claim a file was saved unless a file tool confirmed it.
