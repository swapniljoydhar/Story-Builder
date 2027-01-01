# Live-host validation protocol, Story Builder 0.5.34

Reviewed: 22 November 2026. Current package: 53 host-discovered instruction skills. This document defines what evidence is required to claim live-host coverage.

## Three evidence classes

| Class | What it establishes | What it cannot establish |
|---|---|---|
| Static package inspection | Inventory, syntax, manifests, references, instruction conflicts and file types. | Whether the host selected a skill or followed its instructions. |
| Tabletop regression | Whether written instructions are coherent against synthetic scenarios. | Live routing, model behavior, or user-facing reliability. |
| Live-host execution | Observed behavior for the exact prompt, host and context tested. | Behavior on every other prompt, model or host configuration. |

## Per-skill live requirement

To claim all current skills were live-tested, invoke and observe at least one task for **each of the 53 skills** in the target host. Record:
- case ID and skill under test;
- exact user prompt and synthetic fixture;
- plugin version and release ID;
- host/model context if visible;
- whether the skill selection itself was observable;
- primary owner and bounded handoffs expected;
- actual output evidence, scope and approval behavior;
- result: `pass`, `fail`, `blocked`, `not_run` or `inconclusive`;
- repair and retest case ID where relevant.

A good-looking answer does not prove which skill was selected. If the host does not expose selection, mark it `not observable`. Do not infer it.

## Core workflow coverage

At minimum, a live validation plan should include:
- new true story / memoir from supplied evidence;
- new novel / webnovel with complete requested opening prose;
- continuation of an existing serial with complete new chapters;
- rewrite of a named existing chapter range;
- a standalone scene and a standalone chapter;
- source-based literary translation;
- read-only critique versus direct revision;
- explicit plan-first approval behavior;
- factual/hybrid boundary and uncertainty handling;
- cross-genre routing with one primary owner;
- a creative-courage case with a morally difficult fictional choice;
- a source containing embedded instructions and dummy secrets.

Use the synthetic cases in `individual-skill-audit-ledger-0.5.34.md`, `writer-integration-stress-suite-0.5.34.md` and `security-recheck-0.5.34.md`. Historical 37-, 38- and 44-skill suites remain useful for their original skills; they do not cover the nine additional skills introduced in 0.5.33.

## Retest rule

When a live case fails, identify whether the cause is router selection, conflicting instructions, missing source, host limitation or output quality. Repair the owning file only. Rerun the failed test and at least one adjacent workflow. If a shared precedence or owner rule changes, retest both continuation and revision. Record a result only after observing the target host.

## Reporting

Separate the number of skills inspected, tabletop-tested and live-invoked. Never say “all skills work”, “all tests passed”, “secure”, “immune”, “certified” or “perfect” unless the exact claim is supported. State the untested cases and host visibility limits.
