# Story Builder Release Maintenance Overlay — 0.5.46

Current release: **0.5.46** (26 November 2026). Plugin identity, private USER scope, audience and implicit-invocation policy are preserved.

## Purpose of this correction

The 0.5.45 update successfully saved the new `webnovel-commercial-readiness` skill file and supporting references. A post-update source inventory confirms 54 `skills/<name>/SKILL.md` files. However, the skill catalogue exposed to the current editing session still returns only 53 entries and does not expose the new skill URI. This release corrects documentation so package inclusion is not mistaken for live host discovery.

## Current verification

- Plugin source inventory: **54 skill files**; the new readiness skill and supporting references are present.
- Host skill catalogue in this session: **53 entries**; the new readiness skill was not listed and could not be invoked through the skill reader.
- New readiness workflow: 18/18 targeted tabletop cases recorded in `webnovel-commercial-readiness-regression-suite-0.5.45.md`; this is specification-level coverage, not a live-host execution.
- Static checks: JSON manifests parse; startup prompts preserve their three-entry order and route explicit readiness audits to the new skill; YAML and skill frontmatter parse; changed files and new-skill references exist.
- The 0.5.43 individual-skill, writer-integration and security suites remain inherited historical baselines for the unchanged network.

## Required honesty boundary

Do not report 54 host-discovered skills or say the new skill was run in this session. Treat it as saved in the package, with host discovery / invocation `not observable` or `blocked pending host refresh`. Recheck the skill catalogue after the host reloads or in a fresh Story Builder session before marking the new route live-discovered.

## Scope preserved

No new skill or feature was added in 0.5.46. No executable code, runner, MCP server, external API, dependency, database, connected app or permission was added. The new readiness workflow remains distinct from current platform-policy verification, serial-story architecture, opening craft, progression mechanics, manuscript drafting / revision and continuity validation.
