# Current Package Audit Errata — Story Builder 0.7.2

**Reviewed:** 12 December 2026. This document is the current static package inventory and source-check record for Story Builder 0.7.2. The 0.7.1 audit remains historical evidence.

## 1. Current package inventory

| Package area | Count |
|---|---:|
| Total files | **260** |
| Markdown files | **256** |
| JSON files | **3** |
| YAML metadata files | **1** |
| Instruction skills | **55** |
| Reference documents | **198** |
| Root / metadata files | **7** |

The inventory reconciles: 256 Markdown + 3 JSON + 1 YAML = 260 files; 55 skill files + 198 reference files + 7 root/metadata files = 260.

## 2. 0.7.2 maintenance changes

- Clarified Core Router as the sole routing and integration coordinator, distinct from the single execution owner that performs the user's requested task and owns the final artifact.
- Added an explicit router-first decision sequence to Core Router and strengthened agent onboarding and starter prompts. These are instruction-level measures, not a host-enforced runtime guard.
- Removed the unsupported top-level `skills` property from the portable root `plugin.json`; preserved the `skills: "./skills"` compatibility entry point in `.codex-plugin/plugin.json`.
- Reduced plugin-level `defaultPrompt` from six items to three in both manifests and synchronized the compatibility presentation fields.
- Updated active routing, integration, Runtime Validation, README, release-note and agent-onboarding pointers to 0.7.2.
- Added current 0.7.2 package audit, routing/handoff regression and live-host evidence references.
- Preserved all existing 55 instruction skills and historical references. No skill was added or removed.

## 3. Static checks completed on the rebuilt archive source

| Check | Result |
|---|---|
| Root `plugin.json` parses as UTF-8 JSON | PASS |
| Compatibility `.codex-plugin/plugin.json` parses as UTF-8 JSON | PASS |
| Both manifests report version 0.7.2 | PASS |
| Root portable manifest has no unsupported top-level `skills` field | PASS |
| Codex compatibility overlay retains `skills: "./skills"` | PASS |
| Both manifests contain exactly three starter prompts | PASS |
| Starter prompts match across manifests | PASS |
| Manifest presentation metadata is synchronized | PASS |
| `agents/openai.yaml` parses | PASS |
| All skill frontmatter names match their directory names | PASS |
| All skill frontmatter delimiters and required fields are present | PASS |
| All current active pointers to 0.7.2 references resolve | PASS |
| 19 research-overlay index targets exist | PASS |
| Archive contains 260 unique file paths | PASS |

## 4. Routing and host evidence

The current route/handoff cases are specifications in `skill-routing-and-handoff-regression-suite-0.7.2.md`, not live executions. The current evidence procedure is `live-host-validation-protocol-0.7.2.md`.

This archive inspection cannot verify hosted skill catalogue discovery, hosted source retrieval, actual selection for a conversation, or specialist execution in ChatGPT/Codex. The previously reported custom-plugin skill-reader internal errors therefore remain an external host/runtime issue to retest after updating the package. A direct-read error is recorded separately from ordinary request-time selection.

## 5. Capability limits

Story Builder remains a skills-and-references package. It contains host-selected Markdown instructions, references, manifests and metadata. It declares no custom MCP server, external API, database, script runner, executable workflow engine or package-level runtime guard. The router-first design is an instruction and onboarding improvement; deterministic host selection is not guaranteed. Static validation is not a malware scan, host penetration test or formal security certification.
