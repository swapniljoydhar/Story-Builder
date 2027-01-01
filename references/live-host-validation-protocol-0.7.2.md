# Live-Host Validation Protocol — Story Builder 0.7.2

**Current protocol for Story Builder 0.7.2.** This file defines evidence required before describing a skill, workflow or handoff as live-tested. It does not claim that tests have already been completed.

## 1. Evidence classes

| Evidence class | Establishes | Does not establish |
|---|---|---|
| Static package inspection | File presence, paths, manifests, frontmatter, links, declared tools and source-level consistency | That the host loaded a skill or produced correct work |
| Tabletop regression | Whether written instructions and expected routes are coherent against a stated scenario | Actual host selection, hidden instructions or runtime behavior |
| Live-host execution | Observed behavior for the exact prompt, plugin release, host/model and context tested | Behavior for every prompt, model, host or future release |

## 2. Distinguish discovery, retrieval, selection and execution

Record these as separate observations:

- **Discovery:** the skill appears in the host's available skill catalogue.
- **Source retrieval:** the host can return the exact skill instructions and supporting files.
- **Selection:** the host exposes evidence that the skill was selected for this exact user request.
- **Execution:** the selected instructions materially governed the observed work. Do not infer this solely from answer quality or a skill-name mention.

If a direct skill read returns an internal error, record source retrieval as `blocked`. Do not treat that error alone as proof that the host did not or could not select the skill during an ordinary conversation. If selected skills are hidden, record selection as `not_observable`. Cross-test unrelated skills from the same plugin and control plugins to distinguish package-specific from host-wide failures.

## 3. Per-case record

Record:

- plugin identity, release ID and version;
- host/model context and date;
- exact user prompt and relevant conversation state;
- actual attachments and source coverage;
- selected primary/supporting skills where the host exposes them;
- observed output and relevant excerpt;
- scope, factuality, privacy, approval and external-action behavior;
- result: `pass`, `fail`, `blocked`, `not_run`, `inconclusive` or `not_observable`;
- defect, repair and retest reference, if applicable.

If the host does not expose selected skill names, record `not_observable`. Do not infer activation from answer quality, tool mentions or the model's claim that it used a skill. If instruction retrieval returns an internal error, record retrieval as `blocked`; that alone does not prove the host never selected the skill during a normal task.

## 4. Minimum cross-skill coverage

Exercise at least:

1. new-project development versus premise-only work;
2. new-chapter continuation versus isolated chapter drafting;
3. manuscript revision versus continuation;
4. constructive plot redesign versus read-only red-team audit;
5. stress-test plus authorized structural implementation;
6. prose/reader-experience audit versus structural and continuity audits;
7. chapter sequence versus full novel blueprint;
8. series versus serial architecture;
9. factual/hybrid evidence handoff;
10. one bounded specialist handoff and final integration by the primary owner;
11. project-specific case-study isolation;
12. renamed skill identity and the serial-overlay path;
13. direct-write, review-only and plan-first approval behavior;
14. updated documentation references and deleted release-note link cleanup.

Use `skill-routing-and-handoff-regression-suite-0.7.2.md` for current route/handoff scenarios and `skill-by-skill-stress-suite-0.5.55.md` for the 55 direct-skill fixture set. These are specifications until individually executed.

## 5. Reporting

Never say “all skills work”, “all tests passed”, “runtime verified”, “deterministic routing”, “secure” or “perfect” unless exact scope-matched observations support the claim. Report static inspection, tabletop reasoning and live execution separately. A successful package source read or skill-catalogue listing verifies source/catalogue availability only, not live task routing.
