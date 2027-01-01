# Story Builder Release Maintenance Overlay — 0.5.45

Current release: **0.5.45** (26 November 2026). Plugin identity, private USER scope, audience and implicit-invocation policy are preserved.

## Change summary

- Added `webnovel-commercial-readiness`, a bounded skill for editorial / submission readiness, commercial positioning, early reader promise, installment retention and free-to-paid seam review.
- Added the 26 November commercial-readiness framework, external-source retrieval ledger and 18-case targeted tabletop regression suite.
- Extended progression craft with an optional early payoff / visible advancement loop for advancement-led genres. No fixed Chapter 1 / 2 / 3 formula or reward quota is introduced.
- Added the new workflow to README, startup guidance and release notes. Existing platform policy, serial architecture, opening craft, prose drafting, revision, canon and continuity owners remain in force.

## Source handling

The review uses the accessible part of the user's supplied Inkstone and Royal Road sources plus search-indexed official WebNovel guidance. The exact limits are documented in `platform-writing-source-review-2026-11-26.md`: the Inkstone index was JS-only; seven of eight exact article URLs did not yield verified article text, with one returning 404; the 966110 article was only partially indexed; additional editor and application guidance was accessible by indexed search. Three Royal Road threads were reviewed to varying extents, and forum opinion is treated as anecdotal. User-supplied editorial checklists are labelled as unverified heuristics.

## Registry and tests

- Current host-discovered instruction skills: **54** (53 existing + 1 new).
- New targeted commercial-readiness regression suite: **18/18 pass tabletop**.
- The 0.5.43 individual, writer-integration and security suites remain inherited historical baselines for the unchanged network. They are not represented as 0.5.45 fresh execution.
- Static checks for JSON/YAML package metadata, unique skill names, archive layout and changed references were performed before upload. Read-back verification is reported separately.
- No live-host invocation of every skill, dynamic prompt-injection testing, malware scan, penetration test or formal security certification is claimed.

## Compatibility and boundaries

- No existing skill was deleted. Existing owners remain distinct: platform rules and contract terms stay with `platform-serial-fiction`; long serial structure stays with `serial-story-builder`; progression mechanics stay with `progression-fiction-craft`; manuscript prose remains with the established drafting / revision owners.
- No executable code, runner, MCP server, API, database, background process, dependency, connected app or permission was added.
- Root and compatibility manifests retain the plugin name, author, description, interface, prompt order and existing sharing configuration; only the version and readiness-related startup guidance / keywords are extended.
- This update does not guarantee acceptance, discoverability, retention, revenue or publication readiness.
