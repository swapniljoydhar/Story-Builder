# Current Package Audit Errata — Story Builder 0.6.1

**Reviewed:** 12 December 2026. This is the current inventory and update-specific source-check record. Earlier versioned audit, security and release-maintenance documents remain historical evidence and are not current package status.

## 1. Package inventory

| Package area | Current count |
|---|---:|
| Total files | **263** |
| Markdown files | **259** |
| JSON files | **3** |
| YAML metadata files | **1** |
| Instruction skills | **55** |
| Reference documents | **191** |
| Root / metadata files | **17** |

The inventory reconciles: 259 Markdown + 3 JSON + 1 YAML = 263 files; 55 skill files + 191 reference files + 17 root/metadata files = 263.

## 2. 0.6.1 changes

- Connected Core Router explicitly to `skill-integration-contract-2026-11.md` for multi-skill selection, dependency order, handoffs, bounded returns, conflict resolution and final integration.
- Clarified that Core Router owns primary-owner selection while the integration contract owns shared coordination rules; the route index is a synchronized lookup, not another authority.
- Sharpened the highest-risk discovery distinctions: new-chapter continuation vs isolated chapter drafting, and constructive plot architecture vs read-only red-team auditing. The router also separates prose/reader-experience audits from structural and continuity checks.
- Synchronized current integration/routing documentation to 0.6.1 and added current routing/handoff fixtures and a current live-host evidence protocol.
- Corrected the current inventory to include the third JSON file under `.vscode/settings.json`.
- Removed source-project-specific case-study and missing-material instructions from both universal manifest prompts and agent onboarding. The case-study reference remains available only under the project-identity and relevance rule in the integration contract.
- Preserved all 55 skills, the renamed `serial-story-builder` and `true-story-builder` directories, historical audit ledgers, research overlays and source archives.

## 3. Static checks

The 0.6.0 source inventory contained 55 skill files and 188 references. Before this update, all 55 skill frontmatter names matched their directory names, all 80 inspected relative Markdown references resolved, and no router-mentioned skill identifier was missing. The 0.6.1 patch adds three reference documents and modifies the current router, contract, route index, validation skill, four skill descriptions, manifests, README, release notes and onboarding metadata.

Candidate-package checks for this patch: both JSON manifests parse at 0.6.1 with identical default-prompt arrays; the agent YAML parses; the universal prompts contain no source-project title, project-specific clock, missing-part or source-version instruction; the four changed skill files retain their folder-matching frontmatter names; and all new/edited internal reference targets are present in the inventoried package or added by this patch. After publication, read back the complete inventory and changed files to verify 263 unique paths, 55/55 skill-name/path matches, zero unresolved relative references and synchronized manifests. Record any check that cannot be rerun as `not verified`, not as a pass.

## 4. Tabletop and live-host evidence

`skill-routing-and-handoff-regression-suite-0.6.1.md` contains manual route and integration specifications. The 55 direct-skill fixtures in `skill-by-skill-stress-suite-0.5.55.md` and the 26 case-derived fixtures in `project-derived-craft-regression-suite-0.5.58.md` remain specifications, not live executions.

A live pass requires the exact prompt to be run with the current release active, the resulting artifact to be inspected and the selected primary/supporting skills recorded where observable. Skill catalogue presence, source retrieval or plausible output does not prove host routing. Use `live-host-validation-protocol-0.6.1.md` for reporting limits.

## 5. Capability limits

Story Builder is a skills-and-references package. It contains host-selected Markdown instructions and references, manifests and metadata. It declares no custom MCP server, external API, database, script runner, executable workflow engine or package-level runtime guard. Static validation is not a malware scan, host penetration test or formal security certification.
