# Current Package Audit Errata — Story Builder 0.7.3

**Reviewed:** 12 December 2026. This is the current static inventory and source-check record for the 0.7.3 candidate archive. It does not certify hosted skill retrieval, request-time skill selection, or runtime execution.

## 1. Current package inventory

| Package area | Count |
|---|---:|
| Total files | **265** |
| Markdown files | **261** |
| JSON files | **3** |
| YAML metadata files | **1** |
| Instruction skills | **55** |
| Reference documents | **203** |
| Root / metadata files | **7** |

The totals reconcile: 261 Markdown + 3 JSON + 1 YAML = 265 files; 55 skills + 203 references + 7 root/metadata files = 265 files.

## 2. 0.7.3 maintenance changes

- Added a degraded-mode fallback in Core Router and the shared integration contract. When Core Router is not exposed in the active context, an available skill performs a limited local check, stays within its remit and does not claim router-level coordination.
- Added a current paired-operation routing suite with explicit contrasts for continuation, revision, read-only structural review, prose review, constructive plot design, red-team analysis and authorized repair.
- Added a live-host validation protocol with exact prompts, fresh-conversation guidance and a per-case evidence record. All cases remain specifications until actually run.
- Added a skill-reader diagnostic runbook separating catalogue discovery, source retrieval, request-time selection and execution. It does not claim to reset or repair hosted reader infrastructure.
- Added a reference authority index. Historical audit ledgers, release overlays, security rechecks and old host protocols remain in their original paths; none were deleted or moved.
- Refreshed current pointers in README, Runtime Validation, agent onboarding, the integration contract and stable routing indexes.
- Updated both manifests to 0.7.3 and shortened all three starter prompts to no more than 128 characters each.
- Preserved all 55 skill directories and their identities. No skill was renamed or deleted. No MCP server, API, database or executable orchestration engine was added.

## 3. Static checks

| Check | Result |
|---|---|
| Root `plugin.json` parses as UTF-8 JSON | PASS |
| `.codex-plugin/plugin.json` parses as UTF-8 JSON | PASS |
| Both manifests report version 0.7.3 | PASS |
| Portable root manifest has no unsupported top-level `skills` field | PASS |
| Codex compatibility overlay retains its intended skill path | PASS |
| Both manifests contain the same three starter prompts | PASS |
| Each starter prompt is at most 128 characters | PASS |
| Presentation metadata is synchronized | PASS |
| `agents/openai.yaml` parses | PASS |
| All 55 skill files exist and frontmatter names match directory names | PASS |
| All required skill frontmatter fields and delimiters are present | PASS |
| All 19 research-overlay index targets exist | PASS |
| All 78 explicit Markdown file-path references in the 55 skill entrypoints resolve | PASS |
| Current active references point to 0.7.3 documents | PASS |
| No broken local Markdown hyperlink targets found | PASS |
| Three `app://` deep links are correctly treated as host links, not local files | PASS |
| All 260 source paths from 0.7.2 are retained, with five new current references | PASS |
| ZIP paths are unique and archive integrity test succeeds | PASS |

## 4. Routing and host evidence

The 0.7.3 route cases are written specifications, not completed live tests. The paired-operation scenarios must be run in the target host using the exact prompts and source fixtures. Selection must be recorded as `not_observable` if the host does not expose it.

The previously reported cross-skill Story Builder reader errors remain **reported but not independently reproduced or cleared by this archive build**. The diagnostic runbook separates catalogue discovery, source retrieval, request-time selection and execution. A package change cannot flush a hosted cache, restart a hosted reader or force service-side re-indexing.

| Runtime check | 0.7.3 status |
|---|---|
| Catalogue discovery in target host | NOT RUN in this environment |
| Normal skill-reader retrieval | NOT RUN in this environment; prior error remains reported |
| Core Router selected for a task | NOT OBSERVABLE here |
| Primary owner selection in live tasks | NOT RUN |
| Actual skill execution across all 55 skills | NOT RUN |
| Hosted cache/registry re-index | Not available from package archive workflow |

## 5. Reference cleanup disposition

The authority index distinguishes current documents from historical snapshots. Old audit ledgers, release-maintenance overlays, security rechecks and older live-host protocols have not been deleted or renamed because some preserve unique observations and cross-reference one another. Current active pointers were updated; historical chains were preserved. See `reference-authority-index-0.7.3.md`.

## 6. Capability limits

Story Builder remains a skills-and-references package: host-selected Markdown instructions, reference documents, manifests and metadata. It declares no custom MCP server, external API, database, script runner, executable workflow engine or package-level runtime guard. Router-first routing remains an intended instruction-level behavior, not a deterministic host guarantee. Static validation is not a malware scan, host penetration test or formal security certification.
