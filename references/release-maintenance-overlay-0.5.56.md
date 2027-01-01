# Story Builder Release Maintenance Overlay — 0.5.56 (final inventory correction)

Current target: **0.5.56**. Existing plugin identity, USER scope, PRIVATE discoverability, 55-skill catalogue, skill files and ownership are preserved.

## Correct final package inventory

The final v0.5.56 package contains **255 files**: 252 Markdown, two JSON manifests and one YAML metadata file. The breakdown is 55 skill files, 184 reference documents and 16 root/metadata files. The earlier 252-file count described the package before three reference documents were added in the v0.5.56 errata update.

## Maintained repairs

- `scene-craft` owns one standalone scene; `chapter-drafter` owns a complete chapter and its constituent scenes. The bounded handoff is explicit in both updated package source files.
- `runtime-validation` in the published package source points to the 55-skill v0.5.55 audit, direct-skill fixtures, live-host protocol and current security references rather than treating 54-skill/0.5.48 material as current.
- Agent onboarding, README, routing and integration references were refreshed to agree with the 55-skill architecture.
- The post-update skill URI cache discrepancy is documented. Source readback verifies the published package content; active host registry refresh and live invocation remain unverified.
- No skill was deleted because all 55 have a distinct task or bounded capability.

## Evidence limits

The 55 direct-skill and 30 cross-skill cases are specifications, not executed live-host tests. No malware scan, formal security certification, ACS conformance test or 55-skill live-host run is claimed. See `full-plugin-audit-errata-0.5.56.md` and `security-controls-addendum-0.5.56.md`.
