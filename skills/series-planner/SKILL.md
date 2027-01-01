---
name: series-planner
description: "Use when planning a duology, trilogy or multi-book fiction series, including standalone book arcs, long-range character changes and cross-book payoffs."
---

# Series Planner

Owns architecture **across books**. Use when the author asks for a duology, trilogy, multi-book sequence or a continuing webnovel franchise whose volumes have book-level arcs. It does not own chapter-by-chapter or installment-level architecture. `new-story-development` remains the primary owner for a new project; this skill supplies the bounded series layer.

Do not add sequel hooks or turn a standalone into a series without permission. Do not use this skill merely because a work has many chapters.

## Required model

Record only what the project needs:
- series premise and overarching dramatic question;
- intended end-state of the full series, when known;
- each book's distinct central conflict, climax and local resolution;
- how each book changes the larger situation;
- character trajectories across book boundaries;
- long-range clues, objects, resources, promises and dependencies;
- threads to resolve, transform, defer or intentionally leave open;
- planned canon versus optional proposals.

## Integrity tests

Each book should provide a meaningful local arc appropriate to its genre while changing the larger situation. Do not postpone every payoff to later volumes. Track ages, dates, travel, power changes, knowledge, relationships, resources and unresolved commitments across book boundaries. Avoid a middle volume that exists only to delay an ending. A series may remain open-ended when that is its intended contract.

If the ending of the series is unknown, preserve that uncertainty. Offer distinct structural options rather than declaring one canonical. Do not add a sequel hook to improve marketability without the author's direction.

## Series and serial boundary

- `series-planner` owns cross-book architecture and dependencies.
- `serial-story-builder` owns the long-horizon shape of one continuing serial across arcs, volumes and installments.
- `chapter-planner` turns an approved story/arc structure into a chapter sequence.
- `new-story-development` or `new-chapter-continuation` owns the writing lifecycle and requested prose.
- `canon-manager` records only approved facts; `continuity-validator` checks downstream consistency.

A webnovel can have both a series-level architecture and a serial installment architecture. If both are needed, provide separate, non-duplicative contributions. Do not create a second chapter outline or write prose unless a separate primary workflow explicitly owns that task.

## Output

Produce a series overview, book-by-book arcs, key character trajectories, cross-book promise/payoff map and direct dependencies. Label uncertain or proposed material. State the evidence and scope inspected. Keep the author's chosen ending and boundaries authoritative.
