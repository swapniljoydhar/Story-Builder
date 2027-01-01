# Story Builder Release Maintenance Overlay — 0.5.55

Current release target: **0.5.55**. Existing plugin identity, USER scope, PRIVATE discoverability, ownership and audience are preserved.

## Repairs and maintenance

- Corrected the `chapter-drafter` / `scene-craft` overlap. A standalone single scene is owned by `scene-craft`; a complete chapter is owned by `chapter-drafter`. Scene Craft can supply a bounded method inside a chapter request without drafting overlapping prose.
- Updated `runtime-validation` from the historical 54-skill/0.5.48 audit pointers to the current 55-skill 0.5.55 audit, direct-skill fixture suite, live-host protocol and security addendum.
- Updated agent onboarding, README, automatic routing reference and skill integration contract. They now agree with both current manifests and the 55-skill inventory.
- Added a complete package audit and new 55-skill/30-integration tabletop suite.
- Added a live-host evidence protocol that explicitly distinguishes instruction retrieval from observed skill invocation.
- Added an OWASP/ACS applicability note. The package does not implement runtime hooks or claim ACS conformance.

## Verified before publication

- 247 package files listed: 55 skills, 176 references, 16 root/metadata files.
- 244 Markdown files, two JSON manifests and one YAML metadata file; no executable file found.
- All 55 skill instructions were retrieved via their exact skill URIs; all matching skill files were present.
- Frontmatter names matched package paths; relative reference paths resolved with zero missing targets.
- 19 research skill overlays remain present.
- No skill was found redundant enough to delete. No permission, sharing scope, external service, dependency or executable capability was added.

## Evidence limitations

Static source review and instruction retrieval are not live skill execution. The direct and cross-skill cases are tabletop fixtures. No malware scan, formal security certification, ACS conformance test or 55-skill live-host run is claimed. See `full-plugin-audit-0.5.55.md` and `live-host-validation-protocol-0.5.55.md`.
