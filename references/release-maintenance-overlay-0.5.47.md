# Story Builder Release Maintenance Overlay — 0.5.47

Current release: **0.5.47** (26 November 2026). Plugin identity, `USER` scope, `PRIVATE` discoverability, ownership, audience, and implicit-invocation policy are preserved.

## What changed

- The active source inventory and the current session skill catalogue both expose **54 skills**, including `webnovel-commercial-readiness`. All 54 skill URIs were individually read during this audit. This confirms catalogue discovery and instruction retrieval, not a successful live task route for every skill in every host.
- Replaced the Core Router with an updated 54-skill ownership map and current source / release references.
- Updated pacing guidance with the user-supplied WebNovel editor transcript. It separates plot direction from pacing, accounts for under- and over-pacing, and treats the podcast's arc / chapter checklists as optional diagnostics rather than quotas.
- Expanded the WebNovel / Royal Road source-review file with browser-exported article and forum text. The new material is attributed by displayed title/date and evidence class; it is not represented as a complete Academy crawl.
- Replaced the stale 0.5.16 / 37-skill routing note and 0.5.44 / 53-skill integration contract with current 0.5.47 routing and integration references.
- Added a 54-skill audit ledger, a writer-integration tabletop suite and a security-recheck record for this release.

## Source verification

The connected-browser tool could not list or read the user's Brave tabs in this session. The user supplied a text export of the open pages. That export was read through the Files source and is now reflected in `platform-writing-source-review-2026-11-26.md`. It includes the 4 November 2026 WebNovel Fantasy Podcast EP.04, the 9 September 2026 professional-author lesson, the 31 October 2025 outline guide, four author interviews, and three Royal Road threads. Exact canonical URLs were not retained for the additional Academy articles. The original eight article-ID limitations and non-exhaustive Academy index limitation remain documented.

## Static and tabletop validation

- Plugin inventory: **200 files**, including **54 skill files** and 134 reference files.
- Current skill catalogue: **54 entries**; all 54 URIs were retrieved.
- Skill cross-references: **110** references parsed from the 54 skill files. Packaged references resolve. The project-workspace template filenames are deliberately generated in an author's own workspace and are not plugin package files.
- The current skill documents have distinct owners. Apparent overlaps (scene / chapter / project lifecycle, series / serial / chapter planning, pacing / thriller suspense, voice calibration / editing, canon / workspace persistence) have explicit boundaries. No skill was identified as redundant or useless, so no skill was deleted.
- JSON manifests, YAML metadata, Markdown frontmatter, release pointers, path inventory and ZIP integrity were checked. The package contains no executable plugin function, MCP server, external API, database, dependency package or added permission.
- Writer-integration and security tests are tabletop/static checks, not live-host executions. The exact case outcomes and evidence limits are recorded in the 0.5.47 regression files.

## Historical baselines and precedence

The 0.5.43 individual-skill / writer-integration / security records, 0.5.44 reference-integrity suite, 0.5.45 commercial-readiness suite and 0.5.46 release correction remain historical records for their documented scope. This overlay and the 0.5.47 `core-router`, `automatic-routing-and-ownership.md` and `skill-integration-contract-2026-11.md` are the current authority where an older document's release number, inventory count or routing statement differs. The old 0.5.16 routing matrix is superseded.

## Limits

Skills are host-selected instruction files, not independently executable software functions. URI retrieval does not prove that the host will select and follow each skill for every request. No live task-routing matrix, malware scan or formal security certification was available. Do not claim the plugin is perfect or universally secure. No file-saving or publishing claim is valid without confirmation from the relevant host tool.
