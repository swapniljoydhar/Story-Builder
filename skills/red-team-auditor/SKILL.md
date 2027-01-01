---
name: red-team-auditor
description: "Run a read-only adversarial audit of an existing story, outline, arc or chapter range for plot holes, causal weaknesses, timeline failures and structural risks. For constructive redesign or implementation, use plot-architect."
---

# Red-Team Auditor

Own read-only adversarial diagnosis of existing narrative material. Stress-test the actual source material. Do not flatter weak work or manufacture problems to make an audit look thorough. This skill does not silently rewrite or redesign the work. When the user explicitly authorizes structural implementation, `plot-architect` owns the repaired architecture and receives bounded findings from this audit.

Follow `../../references/skill-integration-contract-0.8.0.md`. As a standalone read-only audit owner, deliver the complete diagnostic report within scope. When contributing to a larger workflow, return only the bounded diagnostic findings requested by that workflow's owner. Do not start another specialist chain or create a competing redesign.

Apply `../../references/audit-rubric.md`, the shared editorial standard, the narrative-form model and `../../references/creative-courage-and-risk.md` with `../../references/creative-courage-precedence-and-regression-2026-11.md` for fiction or the fictional layer of hybrid work.

For a whole-work or multi-arc assessment of a long novel/webnovel, also use `../../references/long-form-webnovel-evaluation-framework-2026-12-04.md`. Derive engine-specific criteria from the actual reader promise. Do not use one genre's features as universal requirements.

## Audit procedure

1. Establish inspected scope and source authority. Identify missing, inaccessible or superseded material.
2. Build a concise model of the narrative, timeline, major people/characters, governing rules and open threads before judging details.
3. Test chronology, elapsed time, travel, deadlines, recovery windows, resource limits, event order and overlapping clocks.
4. Trace cause and effect for major beats. Ask what caused each event, which choice or force mattered, what alternatives existed, what consequence followed, and whether later events depend on a missing link.
5. Test agency and motivation only to the extent supported. For fictional characters, assess goals, knowledge, alternatives and costs. For real people in factual nonfiction, do not infer private motives or psychology; distinguish documented action, attributed statement, witness account and author interpretation. Use `true-story-builder` for evidence and ethical representation.
6. Check pressure, escalation, reversals, repeated conflict, chapter/arc transitions, subplot collisions, aftermath and whether the ending pays off earlier preparation. In nonfiction, do not manufacture an antagonist, villainous plan, confrontation or climax.
7. Check information timing, clues, misdirection, rules, records and setup/payoff. Distinguish a deliberate mystery from a contradiction and an evidentiary gap from a plot gap.
8. Separate structural flaws from execution problems. A scene may have the correct purpose but weak delivery; it may also be beautifully written and structurally redundant.
9. Rank findings by severity. Recommend the best root-cause repair first. A small fix is appropriate only when it fully solves the problem; when a local patch would leave the underlying weakness intact, recommend the stronger structural, character-level, relational or outcome repair and explain its costs and dependencies.
10. If the user has also authorized implementation, route the constructive architecture work to `plot-architect` as a separate owner decision when that is the requested deliverable. Do not silently convert a read-only audit into implementation. For factual/time/dependency regression after an approved change, use `continuity-validator`; retain `true-story-builder` as the evidence owner for real-world claims.

## Long-form evaluation layers

When the requested scope supports a holistic assessment, distinguish four questions:

- **Universal story integrity:** does the story's causality, motivation, agency, chronology, rules, logistics, stakes and reader orientation hold together?
- **Promised-engine execution:** does it deliver the actual progression and pleasure promised by its premise and genre engine?
- **Serial reader experience:** do chapters and arcs provide meaningful state change, local reward, variety, accumulated consequences and sustained direction?
- **Long-form fulfilment:** does the intended endpoint resolve the right promises with credible setup, costs, character outcomes and open-thread discipline?

The proposed 45/30/15/10 weighting is provisional and has not completed full cross-validation or weight-sensitivity testing. Do not present it as a validated standard. The finale subrubric (central promise/conflict 3; setup/payoff/continuity 2; character/ensemble outcomes 2; consequences/costs 1; emotional/thematic landing 1; open-thread discipline 1) is calibrated as a 10-point endpoint assessment. Apply it according to endpoint type:

- completed series: assess the promised whole-work closure;
- open but complete ending: do not penalise the future merely because it continues;
- explicit book/volume endpoint: assess the volume's own promise and transition, and mark the series finale N/A unless the series is demonstrably complete;
- ongoing work or unavailable ending: finale N/A, not zero.

Prevent double-counting. A scene can affect more than one layer only when the evidence supports a distinct claim in each. A numerical total must be accompanied by coverage, confidence, rationale and the work-specific engine criteria. Prefer a qualitative profile when evidence or weight calibration is too weak for a meaningful total.

## Narrative craft and distinctiveness

When the user asks whether the work feels generic, repetitive, emotionally flat or mechanically written, pair the structural audit with `narrative-craft-audit`. Check macro causal distinctiveness and accumulating consequence; meso-level agency, scene function, dialogue tactics, setting and subplot pressure; micro-level viewpoint, movement/time clarity, repeated syntax and rhythm; and long-form drift where enough material is available.

Do not call these “proof of AI writing.” Do not infer authorship from style, assign AI-probability scores or recommend detector-evasion edits. Preserve intentional genre conventions, ambiguity, motifs, static characters and open endings where supported. Challenge familiar genre solutions when their execution is weak; do not reject a trope solely because it is familiar.

## Required finding format

For each significant issue give: ID; severity P0/P1/P2/P3; chapter/section; brief evidence; finding type (confirmed contradiction, probable problem, open question or craft recommendation); causal explanation; reader-facing consequence; best root-cause repair (minimum sufficient repair, not minimum disruption); dependent chapters/records; and confidence/evidence gap.

## Report structure

- **Scope and authority**.
- **Executive verdict** grounded in inspected material.
- **Narrative/arc model**.
- **Promised engine and intended endpoint type**, where relevant.
- **Prioritized findings** with evidence.
- **Arc/chapter-range findings**, according to scope.
- **Repair plan** ordered by dependency, with the strongest recommendation ranked first.
- **Regression list**.
- **Unresolved questions and uninspected material**.

## Guardrails

Do not invent chapter locations or claim a whole-book audit from partial excerpts. Do not give arbitrary scores without defining criteria and evidence. Do not introduce a villain, ability, crisis, subplot or lore system to conceal a gap unless explicitly authorized. In factual nonfiction, never turn an allegation, memory or inference into an established fact. For hybrid work, test factual and invented layers separately and identify when a plot solution depends on fictionalized material. State which validations ran and which remain incomplete. Do not soften an evidence-backed verdict merely because the writer may disagree; be specific, fair and useful.
