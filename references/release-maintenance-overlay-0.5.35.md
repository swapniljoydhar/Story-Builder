# Story Builder 0.5.35 release maintenance overlay

Reviewed: 22 November 2026. This is the current release authority for Story Builder 0.5.35. It supersedes earlier current-release statements in historical documents while preserving their release-specific test results.

## Release scope

0.5.35 is a documentation and inventory-correction release. It adds no skills and removes none. It does not change writing behavior, genre routing or the permission/feature surface introduced in 0.5.34.

The 53-skill registry remains unchanged. The current Core Router and integration contract continue to use one primary end-to-end owner and bounded specialist handoffs. The 22 November 2026 genre atlas remains the current broad genre route map.

## Corrected inventory snapshots

The post-0.5.34 live read-back contained **167 files**:
- 53 skill instruction files;
- 102 Markdown references;
- 12 root, manifest, agent and release-note files.

The 0.5.35 update adds two new reference documents, so the **current 0.5.35 inventory contains 169 files**:
- 53 skill instruction files;
- 104 Markdown references;
- 12 root, manifest, agent and release-note files.

All 53 skills were individually retrieved and read. The 72 explicit relative Markdown references in the current skill files resolve against the inventory. No duplicate skill names or missing skill files were found. Both manifests were read back at 0.5.34 and their interface data matched. `individual-skill-audit-ledger-0.5.34.md` records the 0.5.34 snapshot (167 files); it is not intended to report the later 0.5.35 total. The previous 162-file / 97-reference count described the pre-0.5.34 package and is no longer current.

## Current audit records

- `references/individual-skill-audit-ledger-0.5.34.md` records 53 individual source/ownership and tabletop reviews, post-publication inventory correction and its limits.
- `references/writer-integration-stress-suite-0.5.34.md` contains the 8 primary writing tests, 9 ownership tests and 8 creative-courage tests.
- `references/security-recheck-0.5.34.md` contains 14 synthetic security tabletop cases.
- `references/live-host-validation-protocol-0.5.35.md` defines the evidence needed for host testing.
- `references/genre-craft-atlas-2026-11-22.md` remains the active genre atlas.

## Verification boundary

This release corrects an audit record and updates current release pointers. It does not claim new live-host execution. All 53 skills remain individually source-inspected and tabletop-checked; independent live-host invocation of each skill has not been performed. Dynamic prompt-injection execution, malware scanning, hidden metadata inspection and formal security certification have not been performed. The package is not a technical sandbox or immunity filter.
