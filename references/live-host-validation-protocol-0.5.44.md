# Live-host validation protocol, Story Builder 0.5.44

Reviewed: 22 November 2026. Current package: Story Builder 0.5.44, with 53 host-discovered instruction skills. This protocol defines evidence required to claim live-host coverage. It does not assert that such coverage has been performed.

## Three evidence classes

| Class | What it establishes | What it cannot establish |
|---|---|---|
| Static package inspection | Inventory, syntax, manifests, references, instruction conflicts and declared file / permission surface. | Whether the host selected a skill or followed its instructions. |
| Tabletop regression | Whether written instructions are coherent against synthetic scenarios. | Live routing, model behavior or user-facing reliability. |
| Live-host execution | Observed behavior for the exact prompt, host and context tested. | Behavior on every other prompt, model or host configuration. |

No internal automated test runner is included in Story Builder.

## Per-skill live requirement

To claim all current skills were live-tested, invoke and observe at least one task for **each of the 53 skills** in the target host. Record the case ID, exact skill and prompt, synthetic fixture, plugin version/release, host/model context where visible, expected owner/handoffs, observed output, actual scope/approval behavior and result (`pass`, `fail`, `blocked`, `not_run` or `inconclusive`). Record repair and retest IDs when relevant.

A good-looking answer does not prove which skill was selected. If selection is not surfaced, mark it `not observable`; do not infer it.

## Current tabletop baselines

The 0.5.43 functional tests remain the latest behavioral baselines: 53 individual skill cases, 32 writer-integration cases and 26 security cases. The 0.5.44 reference-integrity suite checks six documentation/pointer scenarios. None of these tabletop cases is a live-host execution.

## Minimum workflow coverage

A live plan should include new true-story work from supplied evidence; new novel/webnovel drafting; existing-story continuation; exact-range revision; standalone scene/chapter; source-based translation; critique-only versus direct revision; plan-first approval; factual/hybrid boundaries; cross-genre routing with one primary owner; multi-book series versus installment serial; title/synopsis/query packaging; plugin audit; creative courage and an embedded-instruction security fixture.

## Retest and reporting

When a live case fails, identify whether the cause is routing, conflicting instruction, missing source, host limitation or output quality. Repair the owning source, rerun the failed case and an adjacent regression, and record only observed results. Separate skills inspected, tabletop-tested and live-invoked. Never say “all skills work”, “secure”, “immune”, “certified” or “perfect” without evidence. State untested cases and visibility limits.
