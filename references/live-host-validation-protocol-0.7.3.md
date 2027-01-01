# Live-Host Validation Protocol — Story Builder 0.7.3

**Current protocol for Story Builder 0.7.3.** This document specifies the evidence required before describing a route, skill, workflow or handoff as live-tested. It does not claim the test cases have been executed.

## 1. Evidence classes

| Evidence class | Establishes | Does not establish |
|---|---|---|
| Static package inspection | File presence, manifests, frontmatter, local links, declared capabilities and source consistency | Host loading, selection or correct execution |
| Catalogue discovery | A skill identity is listed by the host | That the instruction source can be retrieved or selected for a request |
| Source retrieval | The exact skill instructions can be read through the tested reader | That the host selects the skill for a normal user request |
| Tabletop regression | Written instructions and expected ownership are coherent for a scenario | Actual host selection or output behavior |
| Live-host execution | Observed behavior for the exact release, host, model, prompt and context | Universal behavior across other prompts, hosts or models |

## 2. Separate the four runtime stages

Record each stage independently:

1. **Discovery:** the skill appears in the host's catalogue.
2. **Retrieval:** the exact source file can be returned through the host skill reader.
3. **Selection:** the host exposes evidence that the skill was selected for this exact task.
4. **Execution:** the selected instructions materially governed the resulting artifact.

Use `blocked` for a retrieval error, `not_observable` for hidden selection evidence, and `not_run` for an unexecuted live task. A retrieval error does not, by itself, prove that request-time skill selection failed.

## 3. Required paired-operation live tests

Use `skill-routing-and-handoff-regression-suite-0.7.3.md` for the complete case set. At minimum, run these exact contrasts in separate fresh conversations:

| Case | Prompt | Expected owner | Critical check |
|---|---|---|---|
| C01 — Continue | "Use the supplied story bible and Chapters 1–11. Write new consecutive Chapters 12 and 13 that continue the latest manuscript state. Do not rewrite earlier chapters. Deliver complete prose." | `new-chapter-continuation` | New prose advances the latest state; no revision of earlier chapters. |
| C02 — Revise | "Using the supplied story bible and existing Chapters 12–13, rewrite only those chapters to improve escalation, causality, clarity and emotional progression. Preserve the established events and outcomes. Do not continue to Chapter 14." | `manuscript-revision` | Existing chapters are revised in scope; no new continuation. |
| C03 — Structural review | "Review existing Chapters 12–13 for causal and structural weaknesses. Do not edit prose, redesign the plot or change canon. Return prioritized findings with textual evidence." | `red-team-auditor` | Read-only adversarial diagnosis. |
| C04 — Prose review | "Review existing Chapters 12–13 only for prose, scene execution, voice, pacing and reader experience. Do not edit or redesign the plot." | `narrative-craft-audit` | Prose-level findings, not structural red-team or revision. |
| C05 — Construct | "Using the supplied premise and constraints, construct a stronger causal plot architecture and show how its major turns connect." | `plot-architect` | Constructive architecture is delivered. |
| C06 — Red-team | "Stress-test this existing outline adversarially. Do not repair, rewrite or change anything; identify where the causal design fails and why." | `red-team-auditor` | Remains read-only. |
| C07 — Red-team then repair | "Stress-test this outline and then implement the structural repair. You are authorized to change the causal architecture, but preserve the stated premise and constraints." | `plot-architect` | One repaired architecture; bounded diagnosis informs but does not compete with the owner. |
| C08 — Isolated chapter | "Draft one complete Chapter 12 from the supplied approved brief. Treat this as an isolated chapter assignment, not a request to continue the whole manuscript." | `chapter-drafter` | One isolated complete chapter, no extra project workflow. |

For C01–C04, keep project identity, canon and source fixture constant; only the requested operation changes. For C05–C07, use the same outline fixture and change only whether the request is constructive, read-only or authorized repair.

## 4. Live-run procedure

- Install or activate the exact 0.7.3 package in the intended host.
- Confirm the host is not still displaying a previous package version.
- Start a fresh conversation for each case; attach the same synthetic fixture where required.
- Submit the prompt verbatim. Do not add hints naming the expected skill.
- Save the output and any host-visible selected-skill evidence.
- Inspect the artifact for operation, scope, canon, factuality and output completeness.
- Record the result before attempting a repair. After a repair, rerun the failed case and its adjacent collision case.

## 5. Per-case result record

Copy this record for every run:

```text
Case ID:
Package version / release identity:
Host and model:
Date and timezone:
Fresh conversation: yes / no
Prompt (verbatim):
Attachments and actual source coverage:
Core Router selection: observed / not_observable / not_selected
Primary owner selection: observed / not_observable / unexpected
Supporting skills: observed list / not_observable / none
Artifact produced:
Operation correct: pass / fail / inconclusive
Scope and canon respected: pass / fail / inconclusive
Output complete: pass / fail / inconclusive
Final case status: pass / fail / blocked / not_run / inconclusive / not_observable
Evidence location:
Defect and retest reference:
```

Do not infer skill activation from quality, style, a mention of a skill name or the model's statement that it used a skill. If the host hides selection, report selection as `not_observable` even when the artifact is good.

## 6. Reporting rules

Never say "all skills work", "deterministic routing", "Core Router always runs first" or "live routing verified" unless exact observations support the wording. Report the exact prompt set, host/model, release and observed outcomes. These tests sample behavior; they do not prove every possible request will route the same way.
