# Focused Architecture Audit — Story Builder 0.8.0

## Scope

This release clarifies the role boundary between Core Router and primary workflow owners, formalizes bounded specialist orchestration, and adds manual regression specifications. It is a static package/contract revision, not a live-host routing certification.

## Changes

- Core Router now selects exactly one primary owner and ends its routing responsibility after passing a compact handoff.
- The primary workflow owner decides whether specialists are required, selects the smallest sufficient set, integrates their contributions, selects proportionate validation and owns the final deliverable.
- Specialists return bounded work and cannot recursively route, activate other specialists, silently change canon or create competing deliverables.
- Validators return findings to the owner; they do not silently rewrite unless separately authorized and routed.
- Retrieval and selection truth is explicit: `available`, `not_observable`, `blocked`, `not_run` and `inconclusive` are distinct.
- Added the 0.8.0 integration contract, authority index and owner-orchestration regression suite; updated the stable acceptance-suite entry point.
- Updated top-level agent instructions, runtime validation, README and both manifests.
- Preserved all 56 skills and all historical references. No skill was deleted or merged.

## Static package evidence

- Pre-update inventory: 56 skills, 223 reference documents, 286 total files.
- This release adds four reference documents: total 227 references and 290 total files.
- Both manifests use version 0.8.0; existing plugin identity, private USER scope, default prompts, keywords, app bindings and skill path are preserved.
- Core Router frontmatter identity remains `core-router`; its role description now states the routing-only boundary.
- New contract explicitly assigns specialist selection, integration and final accountability to the primary owner.

## Tests and limitations

- Static JSON/YAML parsing, changed-path checks, owner boundary checks, and suite/authority link checks are performed before publication.
- Manual route/owner regression cases are specifications, not executed passes.
- Live-host retrieval, request-time selection, specialist activation and output behavior remain unverified.
- This release does not repair account eligibility, host-side skill retrieval, namespace registration or skill-loading availability.
