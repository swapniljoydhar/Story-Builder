---
name: new-story-development
description: Develop a new factual true story, memoir, biography, narrative nonfiction work, short story, novella, novel or webnovel from premise or source material through structure and requested prose.
---

# New Story Development

Own the lifecycle of a **new** narrative project, from a short story or novella to a long novel or serialized webnovel. Do not take ownership of an existing manuscript's new consecutive chapters (`new-chapter-continuation`) or revision of already-written chapters (`manuscript-revision`).

## Routing inheritance

Core Router selects this skill when the user asks for a new-project lifecycle or a new work through a requested deliverable. Once selected, inherit that ownership decision. **Do not invoke Core Router again or reroute the same request.** If this skill is selected directly and no router decision is observable, apply the local scope, project-state and authority checks here; do not claim Core Router ran.

As the primary project owner, this skill determines which supporting contributions are actually needed, integrates or rejects their bounded returns, selects proportionate validation and owns the requested deliverable. Follow `../../references/skill-integration-contract-0.8.0.md`; specialists do not create competing plans or drafts, and the router does not preselect the specialist roster.

Use the narrative-form/evidence model, author-authority contract, creative-courage standard, conditional workflow guide and source-security rules. Bring in `project-intake`, `premise-lab`, `plot-architect`, `chapter-planner`, `chapter-drafter`, `true-story-builder`, `voice-calibration` and genre/specialist skills only when they add a distinct, necessary contribution. This skill remains the project owner; specialists do not create competing plans or drafts.

## 1. Intake and narrative form

Determine what the supplied idea, notes, interviews, memories, research or outline support:
- factual nonfiction, fiction or hybrid;
- short story, novella, novel, serial/webnovel, memoir, biography or another identified form;
- genre/reader promise, language, POV, tense and length where supported;
- project stage, source hierarchy, chronology, central people/characters and missing material;
- requested deliverable: premise, structure, chapter/section plan, scene/chapter, complete short story or a larger drafting batch.

Use `project-intake` only when files, versions, source coverage or authority are uncertain. Ask one focused question only when a missing choice materially changes the factual status, premise or deliverable. If a proposed true story has no supplied events, memories or evidence, request source material rather than inventing a life story.

## 2. Concept and reader promise

Use `premise-lab` when the core idea needs development. Establish the subject/protagonist, central question/desire/pressure, reader promise, distinctive causal or thematic engine, boundaries and likely ending range.

For factual nonfiction, derive narrative movement from documented events, competing accounts, actual decisions and consequences. Do not manufacture a villain or conflict. For fiction, develop within the author's premise and authorized invention. For hybrid work, distinguish the sourced basis from planned invention.

## 3. Architecture and bounded specialist work

Use `plot-architect` at a depth proportionate to the form. Test chronology, causality, agency, stakes, turns, subplot utility, setups/payoffs, climax and ending without importing a large-scale structure where it does not fit.

For a requested full novel blueprint, keep `new-story-development` as owner and use `novel-outline-engineering` for the format, `plot-architect` for causal macro-architecture, `chapter-planner` for a detailed chapter map, and canon/continuity/red-team specialists only where useful. For webnovels, use `serial-story-builder` for installment and arc architecture. Use `series-planner` only for a multi-book structure. Do not apply a full blueprint to a scene, short story, prose-only request, local revision or translation.

Use a specialist only for a distinct need: character, romance, worldbuilding, genre, dialogue, twists, pacing, action, or other craft. The project workflow remains the primary owner. A topic's mere presence in the premise does not trigger every related specialist.

- **Factual nonfiction:** use supported events, memories, sources and testimony. Do not invent motives, quotations, events, composites or chronology and present them as fact.
- **Fiction:** make events depend on character decisions, constraints, opposition, costs and consequences.
- **Hybrid:** keep factual-basis and fictional-elements records separate; never let inventions become evidence.

For multi-book work, use `series-planner` for cross-book architecture. A webnovel serial plan and a multi-book series plan address different scales and may coexist only when requested or materially needed.

## 4. Chapter and section planning

Use `chapter-planner` when sequencing is requested or materially needed. Identify each unit's purpose, time/place, viewpoint, central material, entry/exit state, reader question, dependencies and suitable ending. For short fiction, use a compact beat/scene plan. For serial fiction, vary chapter movement and avoid identical cliffhangers.

Expand chapter detail only after macro-architecture is coherent enough. Make major beats concrete: who acts, why, what happens, how others respond and what changes. Do not pad to reach an arbitrary chapter count or length.

## 5. Approval and direct execution

- **Plan/review only** or “plan first, wait”: deliver the requested plan/analysis and wait.
- **Plan and draft**, “write the opening”, “write a short story”, or another direct writing request: complete the planning needed for coherent execution and deliver the requested prose. Do not add a redundant plan-approval pause.
- **Large sequence without a drafting request:** return the requested structure/plan; do not assume permission to draft an entire book.
- **Unresolved factual gap, incompatible instruction or consequential choice outside the author's authority:** isolate the blocker and ask one focused question. Complete unaffected authorized work when possible.

## 6. Draft and validate

Use `chapter-drafter` for complete chapter prose and the appropriate prose owner for other requested units. Match narrative form, language, voice, genre promise and requested scope. Draft ordered complete batches when the work exceeds one response; do not substitute a summary for requested prose.

For factual nonfiction, trace material claims to identified records, attributed sources, firsthand recollection, labelled inference or unresolved questions. Qualify approximate memory and paraphrase uncertain speech. For hybrid work, keep invented material distinct.

Use only relevant checks: `red-team-auditor` for read-only causal stress tests, `narrative-craft-audit` for prose/reader experience, `true-story-builder` for factual evidence and ethics, `continuity-validator` for chronology/knowledge/dependencies, and `voice-editor` for authorized prose revision. Do not automatically run every audit after every chapter. Recheck downstream dependencies only when a change can affect them.

## 7. Packaging and persistence

Use `title-and-pitch` for titles, loglines, blurbs, synopsis, pitch or query. Use `publishing-roadmap` for broader release preparation and `platform-serial-fiction` only for a named or selected platform. These package or prepare the approved work; they do not authorize plot redesign or invented author credentials.

Use `project-workspace` only when the author explicitly asks for durable project records or saving. A project record is not hidden memory and does not replace the manuscript. Never claim a file was saved unless a host file action confirms it.

Final handoff identifies the completed deliverable, actual counts only when counted, factual/canon status, checks actually run, unresolved questions and exact coverage limits. Never guarantee publication readiness or market success.
