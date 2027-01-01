# Current Package Audit Errata — Story Builder 0.5.59

**Reviewed:** 10 December 2026. This document supersedes current package-count and update-status statements in earlier README / release documentation where they differ. It supplements the 0.5.58 update errata and earlier historical audit records; those records remain intact.

## 1. Package inventory

| Package area | Current count |
|---|---:|
| Total files | **259** |
| Markdown files | **256** |
| JSON manifests | **2** |
| YAML metadata files | **1** |
| Instruction skills | **55** |
| Reference documents | **188** |
| Other root/metadata files | **16** |

The arithmetic reconciles: 256 Markdown + 2 JSON + 1 YAML = 259 files; 55 skills + 188 references + 16 root/metadata files = 259.

The v0.5.58 package had 258 files, 255 Markdown, 2 JSON, 1 YAML, 55 skills, 187 references and 16 root/metadata files. This release adds one current audit reference and updates existing case-study, runtime-validation, onboarding, README and manifest content. It adds or removes no skills.

## 2. Static checks performed for this update

- Re-read all 55 skill source files through Plugin Creator readback; all 55 requested paths were returned.
- Checked each skill frontmatter `name` against its `skills/<name>/SKILL.md` path: **55/55 matched**.
- Checked relative Markdown links in the 55 skill source files against the current package inventory: **0 unresolved links**.
- Confirmed 259 unique package paths and no duplicate path entries.
- Confirmed both JSON manifests parse, report version 0.5.59 and expose matching interface/default-prompt content.
- Confirmed all 26 SB58 regression identifiers remain unique and all referenced owner skills exist.
- Corrected the project-derived case study's treatment of V41.1: it is the active working authority under the source's declared hierarchy, while the file itself remains explicitly labelled a working copy rather than a newly adopted master.
- Corrected the case study's clock map: four plot clocks (W-Day, G-Day, Purist Day and later Spire T+) plus a separate 90-day administrative schedule.
- Updated both plugin manifests to version 0.5.59 with matching interface instructions; updated README, agent onboarding, release notes and Runtime Validation to point to this errata.

These checks establish source presence, static naming/link consistency, manifest metadata and the specified content corrections. They do not prove that the active skill registry has refreshed or that each skill was selected by a live host.

## 3. Tabletop and live-host evidence

The 26 SB58 cases are synthetic cross-skill test specifications. They are not 26 executed live-host tasks. The existing 55 individual-skill and 30 cross-skill suite remains a separate specification set. Do not sum fixture counts and label them executed tests.

A live-host pass requires the exact task to be run with the current Story Builder release active, the resulting artifact to be inspected, and the observed primary skill selection recorded where the host exposes it. Skill retrieval or plausible output does not prove host routing. Post-publication skill-URI retrieval has returned cached v0.5.57 Runtime Validation text in this session despite the updated v0.5.59 package source; active registry refresh and comprehensive live invocation therefore remain unverified.

## 4. Architecture and capability limits

Story Builder remains a skills-only package: instruction Markdown, reference Markdown, JSON manifests and YAML metadata. It declares no custom MCP server, external API, database, script runner, executable workflow engine, package-level function or runtime guard. Its 55 skills are host-selected instructions, not independently callable software functions.

This package audit is not a malware scan, host penetration test, formal security certification or guarantee of correctness. Do not claim “all functions live-tested”, “perfect”, “secure” or “all skills work in every host” from static and tabletop evidence.

## 5. Disposition

No skill deletion or new overlapping coordinator is warranted. The release keeps Core Router as the sole coordinator, preserves existing primary workflow owners and adds no new skill. It corrects two project-specific precision errors in the case study and keeps the prior 0.5.58 package errata as historical evidence.
