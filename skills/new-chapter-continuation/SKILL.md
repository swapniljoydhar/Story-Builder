---
name: new-chapter-continuation
description: Own writing one or more new consecutive chapters that advance the latest state of an existing manuscript or serial. Use chapter-drafter for bounded complete prose; use manuscript-revision for changes to already-written chapters.
---

# New Chapter Continuation

Owns new chapters that advance an existing narrative from its latest manuscript state. It does not rewrite earlier chapters. The primary deliverable is complete requested prose, not a summary or plan in place of prose. `chapter-drafter` may contribute bounded chapter-prose methods but must not create a competing continuation deliverable.

## Routing inheritance

Core Router selects this skill for new consecutive chapters in an existing manuscript. Once selected, inherit that ownership decision. **Do not invoke Core Router again or reroute the same request.** If selected directly and no router decision is observable, apply the local scope, project-state and authority checks below; do not claim Core Router ran.

As the primary owner, this skill decides whether supporting specialists are necessary, gives them bounded assignments, integrates or rejects their returns, chooses proportionate validation and remains accountable for the complete continuation. Follow `../../references/skill-integration-contract-0.8.0.md`; the router's handoff is not a preselected specialist roster.

Use `workflow-execution-precedence-2026-11.md`, `author-authority-and-delivery-contract.md`, `conditional-workflow-loading.md`, `editorial-standard.md`, `security-boundaries.md` and the relevant narrative-form model. Use `true-story-builder` as a bounded evidence/ethics specialist for factual or hybrid work. Bring in `project-intake`, `canon-manager`, `chapter-planner`, `chapter-drafter`, `voice-calibration`, `continuity-validator`, `red-team-auditor`, `narrative-craft-audit` or `platform-serial-fiction` only when materially useful. `serial-story-builder` may contribute when installment/arc architecture, long-range serial drift or chapter-to-arc promises need distinct attention. `pacing-and-tension` may contribute when escalation, chapter rhythm, suspense or hook design presents a concrete issue. Neither is automatic because the assignment contains multiple chapters or is a webnovel.

## 1. Scope and authority

Resolve the manuscript, existing chapters to inspect, new chapters requested, plan-first instruction, non-negotiables, governing source hierarchy, language, platform and style. Do not repeat known details or ask for a configuration form. If the user directly asks for continuation, plan internally as needed and write the chapters. Wait only for explicit plan-first instructions, material factual/source blockers, incompatible instructions or a consequential decision outside the author's authority.

This skill owns new prose only. A change to an earlier chapter remains a proposal unless the user separately authorizes that existing-text revision. If both continuation and revision are requested, keep the ranges and deliverables distinct; use `manuscript-revision` for the already-written range.

## 2. Bounded source preflight

Use the smallest adequate tier in `conditional-workflow-loading.md`.

1. Identify actual manuscript text and approved plot/canon/evidence sources. Use `project-intake` if versions or authority conflict.
2. Read the final existing chapter in full, plus relevant preceding chapters and direct dependencies needed for the requested bridge. For multi-chapter continuation, inspect enough preceding material to understand active arc movement. A synopsis does not replace the source text.
3. Mark source coverage full, partial, stale or unavailable. If the user requires whole-manuscript inspection, use bounded batches and state coverage.
4. Establish the last scene's POV, time, location, physical state, immediate objective, opposition, unresolved action, character knowledge and reader-visible facts.
5. Infer only details supported by the manuscript or approved project records. Label material inferences; do not invent missing canon or sources.

## 3. Compact continuation model

Reuse approved records. Build only missing/task-relevant entries:
- story state: conflict, objective, resources, constraints and unresolved consequences;
- character state: what each appearing character knows, suspects, misreads, wants and can reasonably do;
- chronology/logistics: time, location, travel, injuries, possessions, communications and simultaneous events where relevant;
- threads/evidence: active clues, promises, mysteries, documents, objects and payoffs;
- voice: POV, tense, distance, diction, rhythm and character-specific dialogue from actual samples;
- reader state: what readers have seen, can infer, misunderstand or expect. Hidden canon is not reader exposure.

For each chapter identify purpose, entry state, POV/place/time, immediate goal/opposition, meaningful choice/event, information movement, threads advanced or deliberately untouched, consequence/cost and exit handoff. `inherit → pressure → choice → consequence → handoff` is a diagnostic, not a rigid formula. Quiet chapters are valid; do not manufacture cliffhangers.

## 4. Draft

Use `chapter-drafter` for complete prose. Match established language, POV, tense, narrative distance, voice, scene mode, rhythm, tone, genre promise and chapter conventions. Preserve effective ambiguity, motifs, repetitions and unusual syntax.

For fiction, make choices and consequences follow from goals, knowledge, constraints and costs. Challenge weak or predictable beats within the user's authority, but do not add unrelated subplots, powers, lore, villains, deaths, identities or revelations without authorization.

For factual nonfiction, draft only from supplied memories, records, testimony and verified sources. Do not invent exact dialogue, private thoughts, motives, dates, actions or sensory details. Qualify approximate memory and attribute testimony. For hybrid work, keep invented material distinct from factual sources.

Apply named-platform rules only when a platform is identified or selected. Verify current requirements when relevant; otherwise use general serial craft without inventing platform policy.

## 5. Targeted validation

Check the requested chapters for causal continuity, character knowledge, motivation/agency, POV/voice, chronology/logistics, clue fairness, thread handling, reader orientation, ending fit and factual attribution where applicable.

Use `continuity-validator` for material cross-chapter dependencies and the deep review protocol for arc-length/high-dependency work. Use `pacing-and-tension` only for a distinct pacing/escalation question; use `serial-story-builder` only when the continuation requires installment/arc-level architecture or long-range serial-drift analysis. Do not run either automatically, and do not run full-book regression for a one-chapter continuation. Do not claim to have checked unavailable or unread chapters. Recheck downstream material only where the new prose can affect it.

There is no fixed iteration count. Continue while a distinct evidence-backed in-scope repair remains useful. Stop when no material defect remains, a user decision/source is needed, another edit would damage effective prose, or the host/context prevents reliable work. Do not loop cosmetically or promise perfection.

## 6. Delivery

Return complete requested chapter prose in order. Give word counts only when reliably counted. Briefly state material continuity/voice/evidence checks actually run, meaningful deviations or open questions, and coverage limits. If response limits require batches, identify completed and pending chapters. Do not call a summary a chapter or claim that a file was saved without confirmation. Use `project-workspace` only for explicitly authorized durable record updates.
