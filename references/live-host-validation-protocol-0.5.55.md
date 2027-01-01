# Live-Host Validation Protocol — Story Builder 0.5.55

Reviewed: 6 December 2026. This protocol describes evidence needed to claim that Story Builder skills work in a live host. It does not claim such coverage has been completed.

## Three evidence classes

| Class | What it establishes | What it cannot establish |
|---|---|---|
| Static package inspection | Inventory, manifests, syntax/frontmatter, references, ownership conflicts, declared file and permission surface. | Whether the host selected a skill or followed it. |
| Tabletop regression | Whether written instructions and handoffs define coherent expected outcomes for synthetic prompts. | Live routing, model behavior or user-facing reliability. |
| Live-host execution | Observed behavior for the exact prompt, host, model and context tested. | Behavior for every prompt, model or host configuration. |

No internal automated test runner or custom runtime harness is included in the Story Builder package.

## Per-skill live requirement

To claim all current skills were live-tested, execute at least one bounded synthetic task for each of the **55** skills in the target host. Record:

- Case ID, exact skill name and exact prompt.
- Synthetic fixture and expected output/owner/handoffs.
- Plugin version/release and host/model context when visible.
- Whether skill selection was exposed by the host. If not, record `not observable`; do not infer it from a good-looking answer.
- Observed output, source/coverage context, actual scope/approval behavior and result (`pass`, `fail`, `blocked`, `not_run` or `inconclusive`).
- Failure cause, repair, failed-case retest and adjacent regression IDs.

A successful `skills__read` or catalogue listing proves instruction retrieval only. It is not a live task invocation.

## Cross-skill and security coverage

At minimum, live regression should cover: new factual project vs new novel; existing continuation vs rewrite; complete chapter vs standalone scene; one primary owner with bounded specialists; plan-first vs direct writing; factual/hybrid boundaries; canon vs evidence; voice calibration vs voice editing; story deconstruction vs own-manuscript critique; series vs serial; platform terms vs editorial readiness; scene/chapter/arc pacing; romance/intimacy/erotica boundaries; plugin audit; embedded-source instruction; privacy/secrets; and explicit file-action authorization.

## Current package evidence

For 0.5.55, the package audit reports 55/55 skill files present, 55/55 skill instruction URIs retrieved, frontmatter/name checks complete and packaged reference resolution complete. These are static/instruction-retrieval findings only. The 55 direct fixtures and integration scenarios in `skill-by-skill-stress-suite-0.5.55.md` are specifications for tabletop/live use, not automatic executions. Live invocation and selected-skill visibility remain unverified here.

## Reporting rule

Never say “all skills work”, “all tests passed”, “runtime verified”, “secure”, “ACS compliant” or “perfect” unless each relevant claim has observed, scope-matched evidence. Report tested, not run, blocked and not observable separately.
