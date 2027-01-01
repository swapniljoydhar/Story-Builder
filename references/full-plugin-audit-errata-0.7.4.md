# Full Plugin Audit Errata — Story Builder 0.7.4

**Release identity:** Story Builder 0.7.4. This document records the scope of the package update and distinguishes static verification from unrun runtime tests.

## Release changes

- Rewrote Core Router as a shorter, high-signal entry skill with clear ownership boundaries and an explicit host-selection limitation.
- Rewrote Runtime Validation to separate discovery, retrieval, selection and execution and to point to the current tests.
- Rewrote Chapter Planner around quick, working and deep planning modes; reduced unnecessary fields and reinforced its boundary with drafting, continuation and revision.
- Added `novel-production-qa` as the single integrated owner for multi-dimensional chapter/arc/whole-novel quality assessment.
- Added a five-dimension QA protocol, a prose-output live test suite, a cross-session persistence suite and a lean webnovel production-cycle guide.
- Preserved the original 55 specialist skills. No unrelated skill or historical reference was deleted.
- Updated manifests, current routing/integration pointers, README and release notes to 0.7.4.

## Intended inventory

The 0.7.3 installed source reported 265 files: 55 skills, 203 references and seven root/metadata files. This update adds one skill and nine references, producing an expected 275-file package: **56 skills, 212 references and seven root/metadata files**. Verify the live source inventory after publication; this arithmetic is not a substitute for read-back.

## Static verification checklist

Record each as `pass`, `fail` or `not_checked` after validation:

- Root and Codex manifests parse and identify version 0.7.4.
- Starter prompts and all unrelated metadata remain unchanged.
- 56 skill directories have matching unique frontmatter names.
- New QA skill appears in the route map and integration contract.
- New reference paths resolve from their referring files.
- Existing 55 specialist files and historical references remain present.
- ZIP integrity passes.
- Plugin Creator read-back reports version 0.7.4 and the new source files.

## Runtime status

At package preparation, the following are **not proven by static inspection**:
- normal skill-reader retrieval for Core Router, Runtime Validation or Chapter Planner;
- request-time Core Router selection or deterministic routing;
- actual prose-test output quality;
- cross-session project persistence and Chapter 150 continuation;
- live execution of all 56 skills.

Use the 0.7.4 live-host protocol to record these separately. Do not convert the test specifications into successful results.
