# Story Builder 0.5.38 release record (superseded by 0.5.39)

Reviewed: 22 November 2026. This is the historical release record for Story Builder 0.5.38. The current release authority is `release-maintenance-overlay-0.5.39.md`. Earlier release records remain immutable history unless explicitly superseded by this overlay.

## Release scope

0.5.38 is a reporting correction after the 0.5.37 post-update audit. The four sections in `writer-integration-stress-suite-0.5.37.md` contain 40 cases (10 end-to-end, 12 ownership, 10 creative-courage and 8 scope/fact/convergence). Its final sentence mistakenly said 30. The corrected report is `writer-integration-stress-suite-0.5.38.md` and records 40/40 tabletop passes. The 0.5.37 test report is preserved unchanged as history.

No skill task definition, owner, trigger, substantive routing rule or writing behavior changed. The `core-router` and `runtime-validation` skill files were updated only to advance their current release-reference pointers. The plugin default-prompt text, audience, permission and executable capability remained unchanged. All 53 skills and their 0.5.37 individual source/tabletop review remain applicable.

## Product identity

Story Builder is a writer and co-writer for factual true stories, memoir, biography, oral history, narrative nonfiction, short fiction, novellas, novels and webnovels. It can develop premises and architecture, write complete requested prose, continue existing works, revise defined ranges, translate literary text and review evidence, voice, continuity and reader experience. Hybrid work keeps documented facts separate from deliberate invention.

## Current inventory

The 0.5.37 inventory contained 174 files: 53 skill files, 109 Markdown references and 12 root/manifest/agent/release-note files. This release adds two Markdown references, giving **176 files**:
- 53 `SKILL.md` instruction files;
- 111 Markdown reference documents;
- 12 root, manifest, agent and release-note files.

No skill was added, removed or renamed. The plugin remains personal/private. Root and `.codex-plugin` compatibility manifests remain synchronized at version 0.5.38. The full plugin-level `defaultPrompt` array and order are unchanged. Agent YAML still retains `allow_implicit_invocation: true` as a boolean.

## Current evidence and references

- `skills/core-router/SKILL.md` is the sole request coordinator.
- `references/skill-integration-contract-2026-11.md` is the current owner and handoff contract.
- `references/individual-skill-audit-ledger-0.5.37.md` records an individual review and a synthetic tabletop case for each of the 53 unchanged skills.
- `references/writer-integration-stress-suite-0.5.38.md` is the corrected 40-case writer integration and creative-courage report.
- `references/security-recheck-0.5.37.md` records the unchanged current synthetic security review (25 tabletop cases).
- `references/live-host-validation-protocol-0.5.35.md` describes the evidence needed for target-host execution; the protocol itself was not changed.
- `references/genre-craft-atlas-2026-11-22.md` remains the current genre map.

## Validation

- 53/53 skill source files remain individually reviewed; 53/53 distinct synthetic tabletop scenarios pass at specification level.
- Writer integration: 40/40 tabletop cases pass in the corrected report.
- Security: 25/25 synthetic tabletop cases pass at specification level.
- Root and compatibility manifests are valid JSON, version-aligned, and preserve the same plugin identity and interface. The original default-prompt content/order and implicit invocation policy are preserved.
- Current internal Markdown references and version pointers are rechecked against the live file inventory.
- Live-host invocation of all 53 skills: **not run**. Host skill selection is not observable in this maintenance flow.
- Dynamic prompt-injection/penetration testing, malware scanning, archive detonation, complete hidden metadata/document-layer inspection and formal security certification: **not run**.

A tabletop pass means the specification describes acceptable behavior for a synthetic scenario. It does not prove that ChatGPT selected or followed the skill in a live conversation. Skills remain host-selected instructions, not executable software functions. Security boundaries remain behavioral instructions, not a sandbox or immunity filter.

## Convergence

The second pass found one reporting defect in the newly added integration suite: the closing case count contradicted the 40 individually recorded cases. The count was corrected in a new release record, preserving the previous report. The affected case arithmetic, manifest, routing pointers and reference inventory were rechecked. No further actionable source defect was found in this scoped pass. This is a verified correction, not a claim of perfection.


For the current release, use `release-maintenance-overlay-0.5.39.md`. The 0.5.38 update corrected the integration-suite total to 40 cases; its writer-integration report remains current and unchanged.
