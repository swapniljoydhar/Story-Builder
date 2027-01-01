# Story Builder 0.5.37 release record (superseded by 0.5.38)

Reviewed: 22 November 2026. This is the historical release record for Story Builder 0.5.37. The current release authority is `release-maintenance-overlay-0.5.38.md`. It supersedes earlier current-release pointers where they conflict. Older release records remain available as history and must not be relabelled as current tests.

## Release scope

This is a focused reference, routing and regression-coverage update. The 53 existing skills remain in place. Their individual purpose, process, trigger, deliverable, handoff and truth/scope boundaries were re-read. A unique synthetic tabletop scenario was reasoned through for every skill. Cross-skill writing, creative-courage and security cases were rerun against the current instruction set.

The update corrects an invalid current pointer in `skill-integration-contract-2026-11.md`: the actual host-validation document is `live-host-validation-protocol-0.5.35.md`; no `live-host-validation-protocol-0.5.36.md` file exists. The integration contract now points to the real document and the new 0.5.37 specification/tabletop records.

No skill was added, deleted or renamed. No external tool, permission, executable capability, API, database, MCP server, dependency or connected app was added. Plugin name, audience and the complete plugin-level `defaultPrompt` value remain unchanged.

## Product identity

Story Builder is a writer and co-writer for:
- factual true stories, memoir, biography, oral history and narrative nonfiction;
- fiction including short stories, novellas, novels and webnovels;
- hybrid narratives that keep documented fact separate from declared invention.

When prose is requested, the primary workflow owns delivery of the complete requested prose within scope. Advice, planning or critique is the deliverable only when the user asks for it. The skills are host-selected instruction files, not 53 executable program functions.

## Current inventory

The 0.5.36 inventory contained 170 files: 53 skills, 105 Markdown references and 12 root/manifest/agent/release-note files. The 0.5.37 update adds four Markdown references, giving **174 files**:
- 53 `SKILL.md` instruction files;
- 109 Markdown reference documents;
- 12 root, manifest, agent and release-note files.

All 53 skill names remain unique. No skill directory is missing from the registered `./skills` tree. The two JSON manifests remain the root portable manifest and its `.codex-plugin` compatibility form; both carry the same plugin identity and version. `agents/openai.yaml` retains implicit invocation as a YAML boolean.

## Current authority and test records

- `skills/core-router/SKILL.md` remains the sole request coordinator.
- `references/skill-integration-contract-2026-11.md` is the current cross-skill handoff and ownership contract.
- `references/individual-skill-audit-ledger-0.5.37.md` records individual source review and one tabletop case for each of the 53 skills.
- `references/writer-integration-stress-suite-0.5.37.md` records writer-lifecycle, ownership, creative-courage and workflow regression cases.
- `references/security-recheck-0.5.37.md` records the current static security review and synthetic security tabletop cases.
- `references/live-host-validation-protocol-0.5.35.md` remains the host-execution evidence protocol. Its version is retained because the protocol file itself was not replaced in this release.
- `references/genre-craft-atlas-2026-11-22.md` remains the current genre route map.

The 0.5.34 audit, writer-stress and security documents are historical baseline records. Their old test results are retained; they are not the current 0.5.37 test report.

## Integration and creative-courage findings

The owner map was checked for duplicate primary ownership and conflicting rewrite scopes. The following distinctions remain intentional: romance arc / whole-work erotica / intimate-scene craft; serial architecture / named-platform policy / multi-book series planning; structural audit / prose audit / continuity validation; project intake / factual evidence / source-integrity review; canon approval / reusable record drafting / persistent file saving; and writing schedule / publication route.

No skill was found to be useless or functionally duplicated. Deleting a small specialist would remove a distinct route or collapse tasks that require different evidence, ownership or output. The 53-skill count remains justified by the current task network.

Creative courage remains an explicit fiction standard: diagnose weak story choices plainly, recommend the strongest story-specific repair, and do not default to a comfortable or conventional outcome. This does not authorize random escalation, gratuitous shock, expanded scope, factual fabrication, non-consensual sexual framing or real-world operational crime/spy instructions. The factuality rules govern nonfiction; fiction permission applies only to the declared fictional layer in hybrid work.

## Validation results

- Static package inventory: **pass**. Current source contained 170 files before the four new references; expected post-update inventory is 174.
- Skill inventory/frontmatter: **pass**. 53 skills, 53 unique names, 53 descriptions, no missing skill entry.
- Skill-specific source review: **pass**. All 53 skill files read individually.
- Per-skill synthetic tabletop checks: **53/53 pass** at specification level.
- Writer integration and creative-courage tabletop checks: **pass** in the documented suite.
- Security tabletop checks: **pass** in the documented suite.
- Local Markdown paths and current release pointers: **pass** after correcting the integration-contract filename; see current scan in the maintenance record.
- Live-host invocation of each skill: **not run**. Host selection is not observable from this maintenance flow.
- Dynamic prompt-injection/penetration testing, malware scanning, hidden document metadata inspection and formal security certification: **not run**.

A tabletop pass means the written requirements describe a coherent and acceptable outcome for the synthetic case. It does not establish that ChatGPT selected or followed that skill in a live conversation. This package is not a technical sandbox or an immunity filter.

## Convergence

The first cross-reference pass found the nonexistent `.0.5.36` host-protocol filename in the integration contract. The filename was corrected to `.0.5.35`, and the routing, integration and security checks were repeated. No second actionable defect was found in the current written ownership model. Stop here rather than make cosmetic edits or claim perfection beyond the checks performed.


For the current release, use `release-maintenance-overlay-0.5.38.md` and `writer-integration-stress-suite-0.5.38.md`. The 0.5.37 suite is retained as the original test record; its final combined-case total was incorrectly stated as 30 although the four sections contain 40 cases. The corrected count is recorded in 0.5.38.
