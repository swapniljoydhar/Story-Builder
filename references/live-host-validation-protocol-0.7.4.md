# Live-Host Validation Protocol — Story Builder 0.7.4

**This file defines test requirements; it does not claim the tests have been run.** Record exact release, host, model, prompt and output for every observed result.

## 1. Separate the stages

| Stage | Evidence | Does not prove |
|---|---|---|
| Discovery | Skill appears in catalogue | Source retrieval or request-time selection |
| Retrieval | Exact instruction source is returned by the tested reader | Host selects it for a prompt |
| Selection | Host-visible selection/telemetry for the task | Instructions governed the output |
| Execution | Artifact conforms to the task and instruction boundaries | Universal behavior for other prompts/models |

If selection is hidden, use `not_observable`. Do not infer it from style, answer quality or the assistant saying it used a skill.

## 2. Required live test groups

- **Routing:** `skill-routing-and-handoff-regression-suite-0.7.4.md`; at minimum compare continuation, revision, read-only audit, prose audit, constructive plot work and integrated QA.
- **Prose quality:** `prose-quality-live-test-suite-0.7.4.md`; run the emotional credibility, distinct dialogue, relationship chemistry, complex conflict, suspense, payoff and chapter-variety cases.
- **Persistence:** `long-form-persistence-regression-suite-0.7.4.md`; test saved-file read-back and a fresh-conversation Chapter 150 continuation. Mark blocked if no host file capability exists.
- **Reader retrieval:** `skill-reader-failure-diagnostic-runbook-0.7.4.md`; compare the normal skill reader against Plugin Creator source retrieval and unrelated plugin controls.

## 3. Run procedure

1. Confirm the active installation and release identity.
2. Start a fresh conversation per test; keep the supplied fixture identical across paired cases.
3. Submit the exact prompt without naming the expected skill.
4. Preserve the complete output and all host-visible selection evidence.
5. Inspect operation, scope, source coverage, prose/craft result, canon, continuity and delivery.
6. Record the result before making a repair. Retest the failed case and its adjacent collision after a change.

## 4. Result record

```text
Case ID:
Package version / release ID:
Host surface and model:
Date/time/timezone:
Fresh conversation: yes / no
Prompt verbatim:
Files/fixture and source coverage:
Core Router selection: observed / not_observable / not_selected
Primary owner selection: observed / not_observable / unexpected
Supporting skills: observed / not_observable / none
Artifact/evidence location:
Operation/scope: pass / fail / inconclusive
Quality/continuity: pass / fail / inconclusive / not_applicable
Final case: pass / fail / blocked / not_run / inconclusive / not_observable
Retest:
```

## 5. Reporting rule

Report exact sample coverage. Passing a sample does not establish deterministic routing or universal prose quality. Never describe test specifications as completed execution.
