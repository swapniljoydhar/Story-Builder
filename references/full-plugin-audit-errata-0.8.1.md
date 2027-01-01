# Focused Consistency Audit — Story Builder 0.8.1

## Scope

This maintenance release resolves four consistency defects identified during the 0.8.0 architecture test. It does not redesign routing, alter the 56-skill inventory, or claim live-host certification.

## Corrections

1. Replaced the stale `routing/integration coordinator` description in the primary-owner map. Core Router is now explicitly the routing authority only; the workflow owner selects specialists, integrates their returns, validates proportionately and delivers.
2. Added explicit references to `skill-integration-contract-0.8.0.md` and owner-specific role boundaries to New Chapter Continuation, New Story Development, Manuscript Revision, Chapter Drafter, Novel Production QA, Red-Team Auditor and Continuity Validator.
3. Added `serial-story-builder` and `pacing-and-tension` to New Chapter Continuation's conditional specialist guidance, with concrete triggers and an explicit statement that neither runs automatically.
4. Updated the current-version labels for `automatic-routing-and-ownership.md` and `conditional-workflow-loading.md` to 0.8.1.

Additional synchronization:
- Added a 0.8.1 authority index and focused regression suite while preserving the 0.8.0 documents as release history.
- Updated the stable acceptance-suite entry point, README, Runtime Validation and top-level agent authority pointers.
- Corrected Core Router's relative paths to root-level references.
- Updated both manifests to 0.8.1 while preserving plugin identity, private USER scope, keywords, default prompts and skill path.

## Static verification

- All 56 existing skills remain present with matching folder/frontmatter names and nonempty descriptions.
- All existing historical references remain; three new 0.8.1 reference documents are added.
- Internal Markdown reference paths resolve against the current package inventory.
- No skill was deleted, merged or renamed.

## Test limitations

The 0.8.1 regression file is a manual test specification. It remains `not_run` until executed in an eligible target host. Static source checks and tabletop consistency checks are not proof of runtime skill selection, retrieval, specialist activation or execution. This release does not change plan eligibility or bypass host Skills restrictions.
