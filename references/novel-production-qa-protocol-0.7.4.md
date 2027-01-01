# Novel Production QA Protocol — Story Builder 0.7.4

This protocol defines the integrated quality assessment owned by `novel-production-qa`. It is an evidence method, not a numerical literary-quality meter or mandatory gate for every chapter.

## 1. Scope first

| Scope | Minimum evidence | Permitted conclusion |
|---|---|---|
| Chapter | Requested chapter(s), relevant lead-in and direct dependencies | Findings about the inspected chapter(s) and immediate context |
| Arc | All chapters in the defined arc plus relevant setup/payoff sources | Findings about that arc and identified dependencies |
| Whole novel | Manuscript coverage map, relevant records, opening/middle/late/ending material and targeted dependencies | Whole-work conclusions only to the extent coverage supports them |

Mark each source range `full`, `partial`, `stale` or `unavailable`. A synopsis, outline or project record is a navigation aid, not a substitute for exact prose where wording or scene execution matters.

## 2. Five dimensions, three levels

| Dimension | Chapter | Arc | Whole novel |
|---|---|---|---|
| Story quality | Local cause, stakes, choice and consequence | Escalation, turns, setup/payoff, non-repeating conflict | Promise, causal engine, accumulated stakes and ending trajectory |
| Character quality | Agency, knowledge, voice and emotional response | Change, relationships, contradiction and earned reversals | Long-range trajectory, agency, stable identity and consequential change |
| Chapter quality | Purpose, orientation, rhythm, scene and ending | Varied chapter functions and connected movement | Pacing distribution, variation and sustained reader value |
| Serial sustainability | Local installment reward and handoff | Arc closure plus forward pressure | Sustainable engine, cumulative consequences, managed threads and no reset drift |
| Reader experience | Clarity, curiosity, emotion and payoff | Investment, anticipation, fatigue and satisfaction | Promise delivery, information control, attachment, closure and deliberate open questions |

These are lenses, not quotas. Omit dimensions that do not apply or cannot be assessed from the supplied material.

## 3. Finding taxonomy

- `confirmed_defect`: objectively checkable contradiction, impossible chronology/logistics, established-rule violation, source conflict or broken prerequisite.
- `high_confidence_craft_weakness`: text-supported mechanism that materially undermines the intended effect.
- `reader_risk_hypothesis`: plausible effect needing broader text or reader evidence.
- `authorial_preference_tradeoff`: an aesthetic alternative, not a defect by itself.
- `not_assessable`: source or coverage gap prevents a reliable conclusion.

Keep severity separate from confidence. Severity describes consequence; confidence describes evidence strength. Do not use one blended score.

## 4. Finding record

For each material finding, capture only what is needed:

```text
ID:
Scope / chapter range:
Dimension:
Classification:
Severity: critical / major / moderate / minor / informational
Confidence: high / medium / low
Exact evidence or location:
Observable mechanism:
Likely reader/story effect:
Counter-evidence or intentional-purpose check:
Recommended repair depth: none / line / scene / chapter / arc / whole story
What to preserve:
Approval needed:
Dependencies and retest:
```

Use actual quotation or precise locations where available. If the observation is interpretive, label it. Do not claim objective proof of a subjective reader response.

## 5. Prose-quality lens

Where prose is in scope, inspect emotional credibility, speaker differentiation, dialogue tactics/subtext, romantic chemistry where promised, interpersonal conflict, scene pressure, suspense, payoff and chapter-function variety. Ask whether each effect is earned by this story's people, history, choices, setting and constraints. Avoid stock requirements such as a cliffhanger every chapter, mandatory banter, fixed emotional beats, identical scene structures or a universal sentence style.

## 6. Integrated specialist use

`novel-production-qa` owns the integrated report. Add specialists only for a distinct unanswered question:
- `narrative-craft-audit`: prose, voice, scene execution and reader experience;
- `continuity-validator`: chronology, knowledge, canon, logistics and dependencies;
- `red-team-auditor`: read-only causal stress test;
- `serial-story-builder`: arc/volume structure and serial drift;
- `pacing-and-tension`, `character-architecture`, `romance-craft`, `dialogue-craft`, etc. only where material.

The QA owner merges overlaps and returns one report. A revision request remains with the appropriate revision/continuation owner. Do not create parallel reports or run all specialists by default.

## 7. Lean tiers

- Quick: one chapter or short range; no workspace rebuild.
- Arc: the specified arc and direct dependencies; compact coverage map.
- Whole novel: bounded batches, source coverage and cross-unit checks; use existing approved records. Persistent record updates require explicit author authorization and a host file capability.

No score threshold establishes that a novel is objectively good. Report what works, what does not, what is uncertain and what should be preserved.
