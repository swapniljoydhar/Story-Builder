# Current Package Audit Errata — Story Builder 0.7.1

**Reviewed:** 12 December 2026. This document is the current inventory and source-check record for Story Builder 0.7.1. Earlier versioned audits remain historical evidence and must not be cited as the current package state.

## 1. Current package inventory

| Package area | Count |
|---|---:|
| Total files | **257** |
| Markdown files | **253** |
| JSON files | **3** |
| YAML metadata files | **1** |
| Instruction skills | **55** |
| Reference documents | **195** |
| Root / metadata files | **7** |

The inventory reconciles: 253 Markdown + 3 JSON + 1 YAML = 257 files; 55 skill files + 195 reference files + 7 root/metadata files = 257.

The seven root/metadata files are `README.md`, `RELEASE_NOTES.md`, `THIRD_PARTY_NOTICES.md`, `agents/openai.yaml`, `plugin.json`, `.codex-plugin/plugin.json` and `.vscode/settings.json`.

## 2. 0.7.1 maintenance changes

- Aligned current package, routing, integration and host-validation references to 0.7.1.
- Added the 0.7.1 routing/handoff regression suite and current live-host evidence protocol.
- Renamed the serial research overlay file to `skill-research-overlays/serial-story-builder.md`, matching the current skill identity and the path already specified in the 19-overlay index.
- Consolidated ten per-version root release-note files from 0.5.27 through 0.5.54 into one concise `references/release-history-0.5.x.md` provenance summary, then removed the redundant root files. Detailed audit ledgers, security records, research overlays and regression specifications remain intact.
- Refreshed README, root release notes, Runtime Validation, agent onboarding and both manifests. Both manifests retain the existing plugin identity, scope, private discoverability and `./skills` entry point.
- No skill was added or removed. No skill behavior, custom MCP server, API, database, script runner or executable workflow engine was added.

## 3. Static checks

The published 0.7.0 source contained 263 unique files: 55 skills, 191 references and 17 root/metadata files. The 0.7.1 candidate inventory reflects removal of ten obsolete per-version root release-note files, addition of four consolidated/current references and a rename of one existing overlay path. The expected current inventory is 257 unique paths.

Required static checks for this release:

- both JSON manifests parse and report 0.7.1;
- both manifests have identical interface/default-prompt content and preserve the existing skill path;
- agent YAML parses;
- all 55 skill frontmatter names match their directory names;
- every relative reference in skill instructions and every current overlay-index target resolves;
- the 19-overlay map points to 19 existing files;
- active pointers in Core Router, Runtime Validation, README, agent onboarding and both manifests resolve to current 0.7.1 references;
- no current file links to a deleted `RELEASE_NOTES_0.5.xx.md` root file;
- the final inventory has 257 unique paths with the counts above.

Record any check not actually completed as `not_verified`; do not infer a pass from the test plan.

## 4. Empty-directory limitation

The maintainer reports that an unused empty directory was removed in 0.7.0. Plugin Creator's file inventory exposes files, not empty directory entries, so this removal cannot be independently confirmed from the source-file listing. The empty-directory change does not alter the file counts above.

## 5. Tabletop and live-host evidence

`skill-routing-and-handoff-regression-suite-0.7.1.md` contains manual specifications. The 55 direct-skill fixtures in `skill-by-skill-stress-suite-0.5.55.md` and the 26 case-derived fixtures in `project-derived-craft-regression-suite-0.5.58.md` remain manual specifications, not live executions.

A live pass requires the exact prompt to run with the 0.7.1 release active, the resulting artifact to be inspected, and selected primary/supporting skills to be recorded where observable. Catalogue presence, source retrieval or plausible output does not prove host routing. Use `live-host-validation-protocol-0.7.1.md` for evidence limits.

## 6. Capability limits

Story Builder is a skills-and-references package. It contains host-selected Markdown instructions, references, manifests and metadata. It declares no custom MCP server, external API, database, script runner, executable workflow engine or package-level runtime guard. Static validation is not a malware scan, host penetration test or formal security certification.
