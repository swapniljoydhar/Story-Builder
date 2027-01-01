# Review charter, protected techniques and coverage

Use this guide to make critique scope explicit and prevent a local observation from becoming an unsupported claim about an entire novel. It complements `manuscript-revision`, `red-team-auditor`, `narrative-craft-audit` and `continuity-validator`; it is not a second review workflow.

## Review modes

Choose the smallest mode that fits the user's explicit request:

- **Outline**: assess planned promise, causality, character decisions, reader-model progression, setup/payoff and constraints. Do not claim defects in unwritten prose, dialogue or scene execution.
- **Chapter**: review the named chapter or small group, using relevant canon and adjacent chapters for context. Do not generalize beyond the inspected scope.
- **Manuscript/range**: inspect every eligible unit in the declared range, track coverage, and synthesize cross-chapter tendencies only after unit-level inspection.
- **Regression**: verify previously identified findings and affected dependencies after a revision. Keep the pass bounded; do not reopen deferred or rejected issues unless evidence materially changes.

A request for drafting, planning, ordinary revision or publication does not automatically authorize an independent full critique. Review is read-only by default. When review and revision are both requested, diagnose first, preserve finding IDs and apply only authorized changes after the relevant approval gate.

## Compact review charter

Before substantial critique, establish only what is material:

```yaml
mode: outline | chapter | manuscript | regression
scope: []
form:
genre:
pov:
style:
completion_stage:
work_promise:
intended_reader_experience:
target_reader:
project_constraints: []
protected_techniques: []
review_axes: []
limitations: []
unresolved_questions: []
```

Derive the charter from the writer's instructions and actual sources. Keep confirmed facts, author plans, inferences and editorial hypotheses distinct. Ask only when a missing decision materially changes the result.

## Protected techniques

Record an unconventional technique when evidence suggests it is intentional and important to the work. Examples include deliberate repetition, nonlinear chronology, unreliable narration, withheld identity, static or opaque characters, open endings, fragmented prose, regional speech, formal experimentation, slow-burn pacing or unresolved relationships.

For each protected technique, state the evidence that it is intentional, the function it serves, what should not be criticized merely because it is unconventional, and the local boundary where an instance may still fail its intended function. A deliberate mystery can still be under-seeded; a recurring motif can still be overused in one scene; an open ending can still fail to answer the central promise. Review execution without rejecting the technique itself.

## Coverage discipline

For a substantial range, keep a compact coverage record:

| Unit | Source actually read | Coverage | Findings |
|---|---|---|---|
| Chapter/section | File and section or line span | full / partial / unavailable | IDs or none |

A synopsis, outline, prior critique or generated summary is not a substitute for reading the requested manuscript text. Mark truncated, inaccessible or missing material explicitly. Do not use `throughout`, `consistently`, `the novel`, or similar whole-work terms until several independent locations support the pattern and the relevant scope has been covered.

## Evidence-backed finding

For each material finding, distinguish observation, interpretation, reader effect, confidence, protected intent, smallest useful revision direction, and dependencies such as prior setup, later payoff, canon record or nearby unit. Do not force a finding count or universal score. If scores are requested, define the scale and ground each score in evidence. Separate structural issues from local wording preferences.

## Regression handoff

When a revision is approved, record each prior finding as `apply`, `defer` or `reject`, with a concise rationale. After applying selected changes, run a focused pass over changed units and direct dependencies: timeline, character knowledge, motivations, rules, objects, clues, relationships, setup/payoff and reader-visible prerequisites. Do not silently widen the revision range. Report resolved findings, remaining issues, newly introduced regressions and unavailable checks.
