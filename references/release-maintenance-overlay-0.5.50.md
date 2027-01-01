# Story Builder release maintenance overlay 0.5.50

Date: 5 December 2026

## Purpose

Add an explicit, reusable Full Novel Blueprint format for authors who want a complete novel-development and outline package. The update connects the requested format to Story Builder's existing narrative architecture, chapter planning, canon, continuity and red-team skills without replacing their ownership.

## Changed components

- Added `skills/novel-outline-engineering/SKILL.md` as the bounded format specialist for full-scale novel blueprints.
- Added `references/full-novel-blueprint-format.md`, preserving the author's ten-part, 27-section master outline structure and detailed chapter template.
- Added `references/novel-outline-blueprint-acceptance-suite-0.5.50.md` with 18 tabletop scenarios and regression checks.
- Updated both plugin manifests and the agent onboarding prompt to version 0.5.50 and the 55-skill inventory; added explicit routing for Full Novel Blueprint requests.
- Updated README and release notes to document the selectable format.

## Ownership and behaviour

- `new-story-development` remains the primary owner for a new novel project.
- `novel-outline-engineering` defines the full-outline format and method only.
- Existing `plot-architect`, `chapter-planner`, `canon-manager`, `continuity-validator`, `red-team-auditor`, `series-planner` and `serial-story-builder` remain bounded contributors with their existing responsibilities.
- The full format is invoked when requested; it is not forced onto short fiction, scene writing, chapter drafting, local revisions, translations or narrow questions.
- Existing projects are read from their authoritative current sources. Approved canon is not silently changed. New major developments and repairs remain proposals until the author's approval rules allow them.
- The chapter outline favours concrete causal beats and state changes while allowing quiet chapters and appropriate variation. It does not impose an arbitrary chapter count, fixed cliffhanger rate or universal three-act structure.
- Canon statuses are made visible, including Confirmed, Approved, Proposed, Inferred, Unresolved, Research needed and Retired, while retaining existing canon-ledger distinctions.

## Inventory and validation

The retrieved 0.5.49 source inventory contained 212 files: 54 skill documents, 145 reference documents and 13 root/metadata files. This update adds one skill, three reference documents (the blueprint format, acceptance suite and this release overlay) and one release-note file, for an expected inventory of 217 files: 55 skills, 148 references and 14 root/metadata files.

Static checks to perform on the overlay: parse both manifests as JSON; confirm manifest version parity; parse the YAML onboarding prompt; check the new skill frontmatter; verify all new reference paths; inspect Markdown structure; confirm no source files are deleted; and validate ZIP integrity.

## Validation limits

The 18 acceptance cases are tabletop specifications. They do not demonstrate live-host skill routing or execution. No universal guarantee of a plot-hole-free novel or publication success is claimed. No live-host test of every skill, malware scan or formal security certification is claimed.
