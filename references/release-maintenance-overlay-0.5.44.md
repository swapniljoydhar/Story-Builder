# Story Builder 0.5.44 release maintenance overlay

Reviewed: 22 November 2026. This is the current release authority. It supersedes the 0.5.43 overlay for current release pointers, documentation links and validation protocol.

## Scope

0.5.44 is a documentation-integrity patch. A post-publication path scan found that several Markdown references in the new 0.5.43 integration contract and README were resolved relative to the wrong directory, and historical protocol filenames in release notes could be mistaken for current links. The active integration-contract and README paths are corrected. Historical records now explicitly identify themselves as historical.

No skill was added, removed, renamed or behaviorally redesigned. The 53-skill registry, private personal scope, implicit-invocation setting and permissions remain unchanged. No executable code, MCP server, external API, database, dependency, connected app or background process was added.

## Current functional test baselines

The latest behavioral tabletop suites remain the 0.5.43 records:
- `individual-skill-audit-ledger-0.5.43.md`: 53 individual skill cases.
- `writer-integration-stress-suite-0.5.43.md`: 32 workflow / route integration cases.
- `security-recheck-0.5.43.md`: 26 synthetic adversarial cases.

The .44 documentation patch adds `reference-integrity-regression-suite-0.5.44.md` with six path/pointer checks. These tests do not claim live-host skill invocation.

## Inventory

The 0.5.43 package contained 191 files: 188 Markdown files, 53 skill files, 126 reference Markdown files and three non-Markdown manifest / agent files. 0.5.44 adds three Markdown references (this overlay, current live-host protocol and reference-integrity suite). Expected 0.5.44 inventory: **194 files**, **191 Markdown files**, **53 skills**, **129 references** and the same three non-Markdown metadata files.

## Validation and limits

Static read-back must confirm both manifests at 0.5.44, matching interface/defaultPrompt values, implicit invocation, all three new reference files, corrected README/integration-contract links and six unique pass markers. The 0.5.43 functional test suites remain the latest behavioral tabletop tests. No new live-host execution, dynamic prompt-injection test, malware scan, penetration test or formal security certification is claimed.
