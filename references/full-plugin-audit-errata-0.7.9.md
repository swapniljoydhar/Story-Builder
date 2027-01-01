# Focused Package Audit Errata — Story Builder 0.7.9

## Scope

This is a focused correction release for stale authority pointers in the top-level agent instructions and Runtime Validation skill. It is a static package audit, not a security certification or live-host routing pass.

## Corrections

- Updated `agents/openai.yaml` to reference `skill-integration-contract-0.7.8.md`, matching Core Router, README and the current handoff authority.
- Updated Runtime Validation so its current package/routing authorities point to the 0.7.9 authority index and current routing/ownership documents.
- Clarified that older 0.7.4 QA/prose/persistence/live-host documents are supporting protocol fixtures, not current package inventories or evidence of 0.7.9 behavior.
- Added the 0.7.9 reference authority index.
- Preserved all 56 skill folders and the historical reference library. No skill, research archive, regression suite or release record was deleted.
- Synchronized both manifests and README to version 0.7.9.

## Static evidence

- Package inventory after this patch: 56 skill folders, 56 `SKILL.md` files, 223 reference documents and seven root/metadata files (286 files total).
- Every skill frontmatter name matches its folder slug; names are unique; all 56 skill folders contain the expected `SKILL.md` entry.
- Current route map, context-depth guide, handoff contract and 0.7.8 routing regression suite are present.
- The top-level agent and Runtime Validation skill now point to the same current authority set.

## Runtime evidence and limits

The normal skill-reader path returned an internal error for the exact Story Builder Core Router, New Chapter Continuation and Runtime Validation URIs during the pre-patch investigation, while Plugin Creator could read the corresponding package source. Catalogue discovery succeeded. Request-time skill selection was not exposed. An unrelated-plugin reader control was unavailable in the exposed skill catalogue.

These observations establish a retrieval blockage in the tested path, not its backend cause. This patch corrects package-level stale references; it does not claim to reset a host reader, flush a cache, trigger re-indexing or repair hidden namespace mappings. Live routing and execution tests remain `not_run`/`blocked` until verified in the target host.
