# Story Builder 0.5.40 release maintenance overlay

Reviewed: 22 November 2026. This is the current release authority for Story Builder 0.5.40. Earlier overlays remain historical records; use this file when an older prompt or document points to a previous release.

## Scope

0.5.40 corrects stale startup and current-release references discovered in a repeat audit. The plugin-level defaultPrompt, compatibility prompt, Core Router, Runtime Validation, current integration contract, agent prompt and documentation now identify the same release and current test records. The task definitions and substantive writing methods of the 53 skills were re-read and tabletop tested; no skill required deletion or a substantive rewrite.

No skill was added, removed or renamed. No MCP server, external API, executable code, dependency, connected app, database, background process or new permission was added. Plugin identity, private personal scope and implicit-invocation policy remain unchanged.

## Product identity and writer behavior

Story Builder is a narrative writer and co-writer for:
- factual true stories, memoirs, biographies, oral histories and narrative nonfiction;
- fiction including short stories, novellas, novels and webnovels;
- hybrid narratives that keep sourced fact separate from declared invention.

When the user requests prose, the primary workflow delivers the complete requested scene, chapter, story, continuation, revision or translation within scope. Planning and critique remain deliverables when that is what the user asks for. The 53 skills are host-selected instruction files, not 53 executable software functions.

## Inventory

The 0.5.39 release contained 177 files. This release adds four Markdown references, for **181 files**:
- 53 skill instruction files;
- 116 Markdown reference documents;
- 12 root, manifest, agent and release-note files.

All 53 skill names remain unique. The root and compatibility manifests retain the same plugin identity, version, presentation and complete three-prompt array. `agents/openai.yaml` retains `allow_implicit_invocation: true` as a YAML boolean.

## Current authority and test records

- `skills/core-router/SKILL.md`: sole request coordinator.
- `references/skill-integration-contract-2026-11.md`: current ownership, handoff, authority and scope contract.
- `references/individual-skill-audit-ledger-0.5.40.md`: individual source review and one separate tabletop case for each of the 53 skills.
- `references/writer-integration-stress-suite-0.5.40.md`: 40 inherited workflow/ownership/creative-courage cases plus 16 new startup and routing regressions.
- `references/security-recheck-0.5.40.md`: 25 inherited security cases plus six new startup/version-integrity cases.
- `references/live-host-validation-protocol-0.5.35.md`: evidence requirements for independent host testing; retained because its protocol itself was not changed.
- `references/genre-craft-atlas-2026-11-22.md`: current genre routing map.

The 0.5.37 and 0.5.38 test records remain historical baselines. They are not the current 0.5.40 regression reports.

## Stress-test findings and repairs

The repeat static pass identified three stale startup/version pointers:
1. Both manifest defaultPrompt arrays still named the 0.5.36 overlay and 0.5.34 test documents as current. They now point to the 0.5.40 overlay and current regression records.
2. Core Router still said the 0.5.38 overlay overrode older references. It now names 0.5.40.
3. Runtime Validation called the registry 0.5.38 and still cited the prior audit records as current. Its pointers and registry label now match 0.5.40.

The historical 0.5.39 overlay now explicitly redirects stale callers to 0.5.40. The agent prompt and current integration contract were updated to match. No skill was deleted: all 53 have distinct triggers, tasks, evidence boundaries or lifecycle responsibilities.

## Validation results

- Live source inventory and manifest read-back: **pass**; expected total 181 files, 53 skills and 116 references.
- Direct skill-catalog reads: **53/53 retrieved and reviewed individually**.
- Individual synthetic skill tabletop tests: **53/53 pass**.
- Writer integration: **56/56 pass tabletop** (40 inherited plus 16 new release regressions).
- Security: **31/31 pass tabletop** (25 inherited plus six new release/version-integrity regressions).
- Root/compatibility manifest version, interface and defaultPrompt equality: **pass**.
- Markdown local-link check and current release-pointer check: to be confirmed by post-publication read-back.
- Live-host invocation and observable selection of all 53 skills: **not run / not observable**.
- Dynamic prompt-injection testing, malware scanning, archive detonation, hidden metadata inspection and formal security certification: **not run**.

A tabletop pass tests documented behavior against a synthetic scenario. It does not prove that the host invoked or followed the skill. Security rules are behavioral instructions, not technical sandboxing or an immunity filter.

## Convergence

The repair targets the specific source of the stale startup chain. The same affected invocation, routing and security cases are retested in the 0.5.40 suites. Stop when the corrected pointers are consistent and no further material defect appears in the accessible source; do not promise perfection or infer unobserved runtime behavior.
