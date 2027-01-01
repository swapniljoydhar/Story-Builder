# Full Plugin Audit Errata — Story Builder 0.5.56 (final inventory correction)

Reviewed: 6 December 2026. This document supersedes the package-count and post-update skill-registry-readback statements in `full-plugin-audit-0.5.55.md`, `security-controls-addendum-0.5.55.md`, `release-maintenance-overlay-0.5.55.md` and the preliminary inventory figures in its earlier 0.5.56 revision. The findings about ownership boundaries, creative courage, source-handling rules and the limits of static/tabletop/live-host evidence remain unchanged.

## 1. Correct final published inventory

The v0.5.55 preliminary correction accurately described the 252-file package before the v0.5.56 errata and security references were added. Those three new reference documents increased the current v0.5.56 inventory. The final published v0.5.56 readback is:

| Package area | Correct current count |
|---|---:|
| Total files | **255** |
| Markdown files | **252** |
| JSON manifests | **2** |
| YAML metadata | **1** |
| Instruction skills | **55** |
| Reference documents | **184** |
| Other root/metadata files | **16** |

The totals reconcile: 252 Markdown + 2 JSON + 1 YAML = 255 files; 55 skills + 184 references + 16 root/metadata files = 255 files.

The 252-file count is retained only as the pre-errata v0.5.55 snapshot. Do not use it as the current v0.5.56 total.

## 2. Corrected skill source and cache evidence

- All 55 skill files remain present in the published package. No skill was deleted.
- All 55 skill instructions were individually inspected in the audit. Three packaged skill files were updated to resolve the chapter/scene ownership conflict and the stale Runtime Validation instructions: `chapter-drafter`, `scene-craft` and `runtime-validation`.
- Plugin Creator's current-release source readback confirmed the updated text for all three files in v0.5.55.
- After publication, the separate `skills__read` URI retrieval continued returning the previous cached content for those same three skill URIs during this session. This may be a registry/cache refresh limitation. It means this audit **cannot confirm that the active host skill registry has reloaded the new versions**, even though the published plugin source files contain the changes.
- Do not claim the host executed the updated instructions or that it selected each skill. Refresh behavior and actual skill selection remain unverified until the target host exposes the updated skill content and an observed task.

## 3. Test status

The 55 direct skill fixtures and 30 cross-skill integration fixtures are test specifications. They have not been run as 85 live-host tasks. Source inspection, manifest/readback checks, exact skill URI retrieval before the patch and reasoning about handoffs do not convert a fixture into an executed pass. No live-host invocation of all 55 skills is claimed.

## 4. Security status

The package remains skills-only: Markdown instructions/references, JSON manifests and YAML metadata. No executable package member, custom MCP server, external API, database, package dependency, script runner, runtime tool hook or package-level callable function was found in the inventory. This is a source/package inventory, not a malware scan, host penetration test, formal security certification or runtime-policy conformance test.

OWASP GenAI LLM Top 10 2026 is used as a risk checklist. OWASP Agent Control Standard is documented as relevant external context, but Story Builder does not implement ACS runtime hooks and does not claim ACS conformance. See `security-controls-addendum-0.5.56.md` for the current security summary.

## 5. Disposition

The v0.5.55 and v0.5.56 publications remain valid. This errata corrects count arithmetic and makes registry-cache uncertainty explicit; it does not invalidate the chapter/scene ownership repair. No additional skill deletion is warranted.
