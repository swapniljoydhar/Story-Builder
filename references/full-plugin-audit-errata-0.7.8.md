# Full Plugin Audit Errata — Story Builder 0.7.8

## Scope

This records the focused correction to factual-narrative ownership and two ambiguous routing fixtures. It is not a full security certification, live-host route-selection report or proof that the normal skill reader is repaired.

## Changes

- Corrected primary ownership for new factual narrative projects: New Story Development owns the complete new-project lifecycle, including memoir, biography, oral history and narrative nonfiction.
- Clarified that True Story Builder owns a focused evidence/memory/sourcing/attribution/ethical-representation assessment only. In new-project development, existing-manuscript continuation and existing-text revision, it contributes bounded factuality support to the corresponding primary owner.
- Aligned the True Story Builder skill description and routing section with that responsibility split so catalogue matching is less likely to imply competing end-to-end ownership.
- Updated Core Router, stable primary-owner map, conditional workflow guide and current handoff contract.
- Replaced the ambiguous memoir route fixture with a focused evidence/ethics-only audit and added an explicit new-memoir-project route.
- Clarified the trilogy-vs-serial collision: three separate books belong to Series Planner; three arcs and chapter installments within Book One of a continuing webnovel belong to Serial Story Builder.
- Added collision tests for new memoir development vs focused memoir evidence audit, and biography continuation vs revision.
- Updated the stable acceptance-suite pointer, default operating prompt, README, release notes, authority index and manifests.
- Preserved all 56 specialist skills; no skill was removed or merged because the issue was overlapping descriptions and project-owner ambiguity, not duplicate capability.

## Static verification plan

- Retrieve all skill files and confirm unique names/frontmatter.
- Confirm each route fixture's expected owner has a corresponding installed skill.
- Confirm the new memoir route maps to `new-story-development` and the evidence-only audit maps to `true-story-builder`.
- Confirm the three-book vs within-book serial fixture names the different scales explicitly.
- Confirm both manifests share the 0.7.8 version and preserve starter prompts.
- Confirm all updated in-package relative references exist.

## Not established

- Whether the host selects Core Router first in a fresh conversation.
- Whether a named specialist is selected for any prompt.
- Whether skill instructions retrieve through the normal reader; prior internal errors remain a separate host issue.
- Whether specialist handoffs occur at request time.
- Whether actual prose or cross-session persistence passes live evaluation.

The regression suite is a manual specification until run in the intended host. Record retrieval failure as `blocked`, hidden selection as `not_observable`, and unexecuted tests as `not_run`.
