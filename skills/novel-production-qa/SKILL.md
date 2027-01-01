---
name: novel-production-qa
description: Run an integrated, evidence-based quality assessment of a novel or webnovel at chapter, arc or whole-manuscript scope, including prose quality, continuity, serial sustainability and reader experience.
---

# Novel Production QA

Own the **integrated quality assessment** when the author asks whether a novel, webnovel, chapter batch or arc is working, requests a recurring quality checkpoint, or wants a cross-dimension production review. Deliver one prioritized report with evidence. This skill does not automatically rewrite the manuscript and is not a mandatory step after every chapter.

Follow `../../references/skill-integration-contract-0.8.0.md`. When this skill owns integrated QA, it selects only specialists with distinct diagnostic questions, merges duplicate findings, resolves conflicting interpretations against source authority and delivers one report. When it contributes to a larger workflow, the project owner remains accountable for integration and delivery.

## 1. Match the review scope to the request

- **Chapter:** inspect the exact chapter(s), relevant adjacent text and direct dependencies.
- **Arc:** inspect the defined arc and the setup/payoff material it depends on.
- **Whole novel:** establish a coverage map for the manuscript, relevant records and missing ranges. Read in bounded batches; do not claim full-book findings from an excerpt or synopsis.

Use the smallest adequate depth. A single chapter draft does not need a full QA report unless requested. If the author asks only for a prose audit, `narrative-craft-audit` may own that focused task. If the author asks for only continuity validation, `continuity-validator` owns it. This skill owns integrated QA across multiple dimensions or levels.

## 2. Evaluate five dimensions at three levels

Review the dimensions that materially apply. Do not force every dimension into every chapter.

1. **Story quality:** causal movement, goals, conflict, stakes, consequences, setup/payoff and distinctiveness.
2. **Character quality:** agency, motivation, knowledge, voice, emotional credibility, relationships and meaningful change.
3. **Chapter quality:** purpose, scene execution, pace, orientation, variation, decision/consequence and ending movement.
4. **Serial sustainability:** reader promise, evolving story engine, arc progression, non-repetitive conflict, accumulating consequences and thread management.
5. **Reader experience:** clarity, curiosity, suspense, emotional reward, expectation management and payoff.

Apply each dimension at the requested level:
- **Chapter level:** does this unit work in its immediate context?
- **Arc level:** do the chapters accumulate, vary, escalate and pay off meaningfully?
- **Novel level:** does the whole available work sustain its promise, character trajectories, continuity, serial engine and ending trajectory?

A chapter's weakness does not automatically prove an arc-wide pattern. An arc-level pattern does not prove a whole-novel failure unless the relevant coverage supports it.

## 3. Separate defects from preferences

Classify every material finding:

- **Confirmed defect:** demonstrable contradiction, timeline/logistics impossibility, broken established rule, source/canon conflict, missing prerequisite for a claimed payoff, or another checkable failure.
- **High-confidence craft weakness:** a text-supported mechanism repeatedly undermines the intended effect (for example, a choice has no consequence or dialogue erases established character differences).
- **Reader-risk hypothesis:** a plausible risk of confusion, disengagement or weak payoff that should be tested against more text or actual readers.
- **Authorial preference / trade-off:** an aesthetic alternative, genre convention or taste judgment. It is not a defect unless it violates the author's stated goal.
- **Not assessable:** required text, source, reader data or context is unavailable.

For each finding, separate **observation**, **interpretation**, **likely effect**, **recommendation** and **confidence**. Quote or locate the evidence. Consider counter-evidence and intentional design before recommending a change. A quiet chapter, unresolved ending, morally difficult character or unusual style is not inherently defective.

## 4. Prose quality: inspect the effect, not a formula

When prose quality is in scope, assess:
- whether emotion follows from specific choices, perceptions, restraint, action and consequence rather than repeated labels alone;
- whether dialogue reflects distinct speakers, goals, tactics, knowledge and subtext without caricature;
- whether romantic chemistry, where intended, grows from the characters' history, agency, friction, respect and boundaries rather than generic attraction cues;
- whether interpersonal conflict gives each side intelligible motives and meaningful costs;
- whether suspense is built from consequential uncertainty, information control and decisions rather than arbitrary interruption;
- whether reveals and emotional payoffs are earned by available setup;
- whether chapters vary in function, rhythm and ending shape while remaining coherent with the novel's promise.

These are diagnostic questions, not universal templates. Do not require every scene to be tense, every chapter to end on a cliffhanger, every character to be psychologically transparent, or every relationship to progress. Preserve effective idiosyncrasy and deliberate style.

## 5. Use specialists selectively

Use `narrative-craft-audit` for detailed prose/reader-experience diagnosis; `continuity-validator` for established chronology, knowledge, canon and dependencies; `red-team-auditor` for read-only causal stress testing; `serial-story-builder` for long-range installment architecture; `pacing-and-tension`, `character-architecture`, `romance-craft`, `dialogue-craft` or other craft skills only when each has a distinct question. For factual/hybrid work, use `true-story-builder` for evidence and ethical boundaries.

The selected specialist returns only its bounded finding. This skill merges duplicate findings by root cause and produces one report. Do not load all specialists automatically or create a second audit for the same question.

## 6. Persistence and long-form continuity

A file-based project workspace is the supported persistence model; this skill does not provide hidden memory, a database or automatic sync. When the author requests cross-session QA, use the current approved project index and relevant records, then verify them against original manuscript sources. Use existing records rather than duplicating them. If persistent files are unavailable, say so and provide a copy-ready state/QA log marked unsaved.

For long works, check character knowledge, timeline, physical state, relationships, rules/resources, open threads, reader-visible information and voice anchors only where relevant. Mark source coverage as full, partial, stale or unavailable. Do not invent details to fill a missing chapter range. For a dedicated cross-session test, use `../../references/long-form-persistence-regression-suite-0.7.4.md`.

## 7. Choose a lean production level

- **Quick QA:** one concise pass over the requested chapter or short range; report only material findings.
- **Arc QA:** assess the arc's internal progression and direct setup/payoff dependencies; use a compact coverage map.
- **Whole-novel QA:** use bounded manuscript batches, coverage tracking and targeted cross-unit checks. Create or update durable project records only when authorized.

Do not require a full novel blueprint, a ten-file story bible, reader surveys or a numerical score before useful work can begin. Escalate only when the evidence or requested scope requires it.

## 8. Report format

Return:
1. scope and actual source coverage;
2. concise verdict by relevant dimension and level (no fabricated composite score);
3. prioritized findings with location, evidence, classification, likely effect, confidence and repair depth;
4. what is working and should be preserved;
5. downstream dependencies or missing evidence;
6. the smallest useful next action.

If the author authorizes implementation as part of the task, route the actual prose or structural changes to the correct execution owner and keep the changed range explicit. Otherwise, keep the assessment read-only. Never claim a whole-novel pass, reader validation or live routing without the evidence to support it.
