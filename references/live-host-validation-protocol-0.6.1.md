# Live-Host Validation Protocol — Story Builder 0.6.1

**Current protocol for Story Builder 0.6.1.** This file defines what evidence is needed before describing a skill, workflow or handoff as live-tested. It does not claim that the tests have already been completed.

## Three evidence classes

| Evidence class | What it establishes | What it does not establish |
|---|---|---|
| Static package inspection | Files, paths, manifests, frontmatter, links, declared tools and source-level consistency | That the host loaded a skill or produced correct work |
| Tabletop regression | Whether written instructions and expected routes are coherent against a stated scenario | Actual host selection, hidden instructions or runtime behavior |
| Live-host execution | Observed behavior for the exact prompt, plugin release, host/model and context tested | Behavior for every prompt, model, host or future release |

## Per-skill live record

For each test, record:

- plugin identity, release and version;
- host/model context and date;
- exact user prompt and relevant conversation state;
- actual attachments and source coverage;
- selected primary/supporting skills where the host exposes them;
- observed output and the relevant excerpt;
- scope, factuality, privacy, approval and external-action behavior;
- result: `pass`, `fail`, `blocked`, `not_run`, `inconclusive` or `not_observable`;
- defect, repair and retest reference when applicable.

If the host does not expose selected skill names, record `not_observable`. Do not infer skill activation from a good answer, tool mentions or the model's claim that it used a skill.

## Cross-skill coverage

At minimum, exercise:

1. new-project development and a full blueprint;
2. new-chapter continuation versus isolated chapter drafting;
3. manuscript revision versus new continuation;
4. constructive plot redesign versus read-only red-team audit;
5. prose/reader-experience audit versus structural and continuity audits;
6. factual/hybrid evidence handoff;
7. chapter plan versus full novel blueprint;
8. series versus serial architecture;
9. commercial readiness versus named-platform policy;
10. source conflict, source injection and project-specific reference isolation;
11. approval/scope behavior for direct writing, plan-first and review-only requests;
12. one bounded specialist handoff and final integration by the primary owner.

Use `skill-routing-and-handoff-regression-suite-0.6.1.md` for the current manual scenarios and `skill-by-skill-stress-suite-0.5.55.md` for the 55 direct skill fixtures. These remain test specifications until each exact case is run.

## Reporting rule

Never say “all skills work”, “all tests passed”, “runtime verified”, “deterministic routing”, “secure” or “perfect” unless the exact scope has corresponding observed evidence. Report static inspection, tabletop reasoning and live execution separately. A successful package source read or skill-catalogue listing verifies source/catalogue availability only, not live task routing.
