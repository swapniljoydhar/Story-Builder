---
name: manuscript-revision
description: Diagnose and revise a defined range of existing chapters in a novel, webnovel, memoir, biography or narrative nonfiction work while preserving authorized scope, voice, canon and evidence.
---

# Manuscript Revision

Owns revision of existing prose within the user's defined range. It does not write new continuation chapters. For a sentence, paragraph or short passage edit, use `voice-editor` rather than activating this chapter-range workflow.

## Routing inheritance

Core Router selects this skill for revision of already-written chapters or a defined existing manuscript range. Once selected, inherit that ownership decision. **Do not invoke Core Router again or reroute the same request.** If selected directly and no router decision is observable, apply the local scope and authority checks below; do not claim Core Router ran.

As the primary revision owner, this skill scopes the authorized range, decides which distinct specialist contributions are necessary, integrates or rejects their bounded returns, selects targeted regression checks and owns the revised deliverable. Follow `../../references/skill-integration-contract-0.8.0.md`; do not create a competing owner or allow specialist suggestions to expand the rewrite range.

Apply `workflow-execution-precedence-2026-11.md`, `author-authority-and-delivery-contract.md`, `conditional-workflow-loading.md`, `editorial-standard.md` and `security-boundaries.md`. For factual/hybrid work, use `true-story-builder` for bounded factuality and ethical-representation review.

## 1. Read the requested operation correctly

- **Review/critique only:** analyze and recommend; do not revise.
- **Direct rewrite/edit/polish of defined chapter(s):** diagnose proportionately, then revise the requested range in-chat. Do not stop for redundant approval.
- **Plan-first / wait for approval:** return the requested plan and wait.
- **Deep rewrite / restructure / take ownership:** implement the strongest in-scope repair authorized by the user, record meaningful story changes and check direct dependencies.
- **Prose-only edit:** preserve events, decisions, relationships, clues, chronology and outcomes. Report structural defects separately rather than quietly changing them.

Ask only for a missing essential source or a consequential decision outside the user's authority. Continue unaffected authorized work where possible.

## 2. Establish range and source authority

1. Identify exact analysis and rewrite ranges. Never expand the rewrite range silently.
2. Determine the governing source hierarchy from current author instruction and approved project records.
3. Use `project-intake` for competing versions, incomplete files or unclear provenance.
4. Read target chapter(s) in full in bounded batches. For local/single-chapter edits, inspect relevant adjacent material and direct dependencies. For arc/full-project work, use `deep-manuscript-review-protocol.md` and track exact coverage.
5. Mark relevant source coverage full, partial, stale or unavailable. A synopsis or previous review is a navigation aid, not a substitute for text.

## 3. Diagnose at the correct level

Locate the observable problem: sentence/passage (meaning, clarity, rhythm, repetition, grammar); scene (objective, opposition, tactics, blocking, subtext, turn); chapter (purpose, POV, pacing, information, emotional movement); character/relationship (motivation, agency, knowledge, leverage, trust, voice); arc/structure (causality, stakes, escalation, setups/payoffs); or evidence/continuity (source status, attribution, timeline, logistics, rules, dependencies).

For material findings, record location/evidence, mechanism, reader effect, repair depth and what must be preserved. Do not infer a whole-book flaw from one sample.

## 4. Revise only what is authorized

Use `voice-editor` for local prose and `chapter-drafter` only when new complete prose is requested within the revision scope. Preserve the author's voice through positive anchors from actual text, not generic polish. Do not add artificial imperfections or detector-evasion tactics.

For fiction, implement the strongest authorized root-cause repair. Do not sanitize the declared genre or add shock, subplots, powers, lore, named characters, reveals or twists without causal purpose and authority.

For factual nonfiction, do not increase certainty, invent dialogue, actions, motives, private thoughts or sensory details, or turn inference into fact. Maintain attribution, recollection limits, disagreement and unknowns. For hybrid work, keep factual and invented layers distinct.

## 5. Targeted regression

After editing, recheck only what the change can affect: meaning/voice/POV; scene and chapter causality; character knowledge and clues; timeline/location/injuries/possessions/resources; direct dependent chapters and payoffs; factual status and attribution.

Use `continuity-validator` for material cross-chapter dependencies and `narrative-craft-audit` for distinct reader-facing prose issues when needed. Escalate to the deep protocol only when the edit affects an arc or multiple dependencies. An uninspected downstream chapter remains unverified.

There is no fixed revision-iteration count. Continue while an evidence-backed in-scope improvement remains useful. Stop when no material issue remains, another edit would harm effective material, the next step requires user authority/evidence/expanded scope, or the available host/context prevents reliable work.

## 6. Delivery

Return the complete revised text for every requested chapter, not excerpts unless requested. Include a concise change log for meaningful changes, actual word counts only when counted, checks actually run, unresolved issues and coverage limits. Keep suggestions outside the rewrite range separate. Do not claim files were saved without a confirmed host action. Use `project-workspace` only for explicitly authorized durable record updates.
