---
name: runtime-validation
description: Audit Story Builder package integrity, router/owner boundaries, skill retrieval, specialist handoffs and live-host writing behavior. Separate static checks, tabletop cases and observed execution.
---

# Runtime Validation

Use this skill when the author asks to test or diagnose Story Builder itself. It is an instruction-only audit skill; it adds no test runner, server, API, database, automatic routing guard or cache-reset capability.

## 1. Validate the architecture in separate stages

1. **Discovery:** does the host catalogue list the plugin/skill identity?
2. **Retrieval:** can the normal skill reader return the full `SKILL.md`?
3. **Selection:** does the host expose evidence that Core Router or the expected owner was selected?
4. **Handoff:** is there observable evidence that the primary owner received the route and any specialist instructions were actually made available?
5. **Execution:** does the deliverable follow the owner's scope, specialist contributions and requested operation?
6. **Integration/validation:** did the owner reconcile findings and perform the checks it claims?

Do not treat one stage as proof of another. A Plugin Creator source read proves that package source can be inspected; it does not prove normal skill retrieval, request-time selection or specialist activation. A plausible artifact does not prove which hidden skills ran.

## 2. Current authorities

- `../../references/reference-authority-index-0.8.1.md` — current authority map.
- `../../references/automatic-routing-and-ownership.md` — primary-owner map.
- `../../references/conditional-workflow-loading.md` — minimum adequate source and specialist scope.
- `../../references/skill-integration-contract-0.8.0.md` — router/owner/specialist/validator roles and integration rules.
- `../../references/skill-routing-and-handoff-regression-suite-0.7.8.md` — established route/collision cases; manual specifications.
- `../../references/skill-owner-orchestration-regression-suite-0.8.1.md` — owner integration, authority-map consistency, owner contract adoption and conditional continuation specialists; manual specifications.
- `../../references/automatic-routing-acceptance-suite.md` — stable test entry point.
- `../../references/full-plugin-audit-errata-0.8.1.md` — current static audit and evidence limits.

Older versioned QA, prose, persistence and live-host documents remain supporting protocol fixtures where their scope applies. Historical tests are not current package inventories or proof of 0.8.1 live behavior. Resolve conflicts using the 0.8.1 authority index and the current 0.8.0 integration contract.

## 3. Router and owner validation

Core Router has one responsibility: classify and select exactly one primary owner. It must not choose the owner's specialist roster, execute the task, integrate specialist findings or create a competing plan/draft.

The selected primary owner inherits the route, inspects actual sources and constraints, selects the smallest sufficient set of bounded specialists, integrates or rejects their findings, selects proportionate validation and owns the final deliverable. A standalone specialist request may route directly to that specialist as primary owner.

Specialists return bounded methods/findings/evidence and cannot recursively delegate, silently alter canon or create competing deliverables. Validators return findings; they do not silently rewrite. Read `../../references/skill-integration-contract-0.8.0.md` for the full contract.

## 4. Test levels

- **Static:** inspect manifests, inventory, frontmatter, references, routing ownership, contract wording and file paths.
- **Tabletop:** apply a synthetic prompt to the written route/owner rules and compare the decision with the expected owner and responsibilities. This tests instructions only.
- **Live host:** use a fresh conversation on the target host/version; capture selection/retrieval evidence where visible and inspect the actual artifact. Hidden selection remains `not_observable`.

Do not report a manual test suite as passed unless each named case was executed and recorded. A suite specification remains `not_run` until run in the target host.

## 5. Retrieval failure diagnosis

When a reader returns an internal error, record the exact catalogue URI, folder slug, frontmatter name, release ID/version, timestamp/timezone, host/surface, exact error, package-source read result, and unrelated-skill control if available. Test Core Router, at least two ordinary Story Builder skills, and one unrelated plugin skill when a control is available. Record each result separately, including timestamps where possible.

Interpret evidence carefully:

- Catalogue metadata visible + full `SKILL.md` retrieval failure = discovery succeeded; content retrieval failed.
- Plugin Creator source readable + normal skill reader failing = package source is inspectable; normal retrieval remains blocked.
- Correct task classification without visible retrieval evidence does not prove full skill execution. The model may be using metadata, top-level instructions or information already present in context.
- A plan to hand off to an owner or specialist is not evidence that the host loaded that skill.
- Do not rename or delete unrelated skills solely because several URIs fail together.

A package update can correct source paths, frontmatter, references and instructions. It cannot flush a hosted cache, restart a reader service, inspect hidden registry state, grant plan eligibility or force host re-indexing.

## 6. Result vocabulary

Use these states consistently:

- `available`: the host made the full skill instructions available for the task.
- `not_observable`: the host hides whether selection or activation occurred.
- `blocked`: required skill content/source could not be retrieved.
- `not_run`: a specified test or validation was not performed.
- `inconclusive`: observed evidence does not resolve the question.

Never claim deterministic routing, completed specialist handoffs, successful full-skill retrieval, or passed validation without evidence for that exact claim.

## 7. Reporting

Record the actual sample tested, not the whole system by assumption. Include exact prompts, attachments/source coverage, version/release, host/model/surface, observed owner and supporting skills where exposed, retrieval state, artifact, validation and limitations. Do not turn every ordinary writing request into a package audit.
