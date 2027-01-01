# Current Package Audit Errata — Story Builder 0.5.58

**Reviewed:** 10 December 2026. This document supersedes current package-count statements in earlier README / release documentation where they differ. It supplements, and does not silently replace, the historical 0.5.55 and 0.5.56 audit records.

## 1. Package inventory

| Package area | Current count |
|---|---:|
| Total files | **258** |
| Markdown files | **255** |
| JSON manifests | **2** |
| YAML metadata files | **1** |
| Instruction skills | **55** |
| Reference documents | **187** |
| Other root/metadata files | **16** |

The arithmetic reconciles: 255 Markdown + 2 JSON + 1 YAML = 258 files; 55 skills + 187 references + 16 root/metadata files = 258.

The 0.5.57 inventory before this overlay was 255 files, 252 Markdown, 2 JSON, 1 YAML, 55 skills, 184 references and 16 root/metadata files. This release adds three reference documents and changes existing metadata/instructions; it adds or removes no skills.

## 2. Static checks performed for this update

- Inspected all 55 skill source files through Plugin Creator readback; all 55 requested paths were returned.
- Checked each skill's frontmatter `name` against its `skills/<name>/SKILL.md` path: **55/55 matched**.
- Checked relative Markdown links in the 55 skill source files against the current package inventory: **0 unresolved links**.
- Confirmed the pre-update package inventory had 255 unique paths and no duplicate path entries.
- Added a case-study transfer reference, a 26-case integration regression specification and this current inventory errata.
- Updated both plugin manifests to version 0.5.58 with matching interface instructions; updated the README, agent onboarding, release notes and Runtime Validation skill to point to the current materials.
- Preserved the existing 55-skill network, plugin identity, private discoverability and source-file ownership model.

These checks establish source presence, static naming/link consistency and manifest metadata only. After publication, retrieve the current release source again to verify the overlay and counts. A successful update response is not proof that the active skill registry has refreshed.

## 3. Tabletop and live-host evidence

`project-derived-craft-regression-suite-0.5.58.md` defines 26 synthetic cross-skill fixtures. They are **test specifications**, not 26 executed live-host tasks. The existing 55 individual-skill and 30 cross-skill suite remains a separate specification set. Do not sum fixture counts and label them executed tests.

A live-host pass requires the exact task to be run with the current Story Builder release active, the resulting artifact to be inspected, and the observed primary skill selection recorded where the host exposes it. Skill retrieval or plausible output does not prove host routing. Registry refresh and all-skill live invocation remain unverified unless separately observed.

## 4. Architecture and capability limits

Story Builder remains a skills-only package: instruction Markdown, reference Markdown, JSON manifests and YAML metadata. It declares no custom MCP server, external API, database, script runner, executable workflow engine, package-level function or runtime guard. Its 55 skills are host-selected instructions, not independently callable software functions.

This package audit is not a malware scan, host penetration test, formal security certification or guarantee of correctness. Do not claim “all functions live-tested”, “perfect”, “secure” or “all skills work in every host” from static and tabletop evidence.

## 5. Disposition

No skill deletion or new overlapping coordinator is warranted. The update keeps Core Router as the sole coordinator, uses existing primary workflow owners, adds one bounded project-derived reference and one regression pack, and refreshes Runtime Validation's current pointers. Existing source material and the 0.5.55/0.5.56 historical audit trail remain intact.
