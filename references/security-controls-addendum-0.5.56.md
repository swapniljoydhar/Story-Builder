# Security Controls Addendum — Story Builder 0.5.56 (final inventory correction)

Reviewed: 6 December 2026. This addendum supersedes the inventory table in `security-controls-addendum-0.5.55.md` and its preliminary 252-file count. It records the final v0.5.56 package inventory and current source-level security limits. It does not add a technical guard, input filter, runtime hook, external service or permission system.

## Current package surface

- **255 package files:** 252 Markdown files, two JSON manifests and one YAML agent metadata file.
- **55 instruction skills**, 184 reference documents and 16 root/metadata files.
- No packaged executable, script, shell entry point, MCP server, external API, database, package dependency, custom callable function or runtime tool hook was found in the package inventory.
- Skills are host-selected Markdown instructions. Their text is behavioral guidance, not a technical sandbox. Actual permissions and enforcement are controlled by the host.
- Plugin Creator's current-source readback confirmed the three changed skill documents in v0.5.55. The separate `skills__read` retrieval continued returning previous cached text for those three URIs in this session; active host registry refresh and runtime invocation remain unverified.

## Current external security references

1. **OWASP GenAI LLM Top 10 2026.** The current edition was published on 4 August 2026. Its categories include prompt injection, sensitive information disclosure, excessive agency, supply chain, data/model poisoning, unbounded consumption, misinformation, hidden context exposure, vector/embedding weaknesses and improper output handling. Sources: https://github.com/GenAI-Security-Project/GenAI-LLM-Top10 and https://github.com/GenAI-Security-Project/GenAI-LLM-Top10/blob/main/2026/README.md.
2. **OWASP Agent Control Standard (ACS).** OWASP announced ACS on 1 September 2026 as a standard for platform hooks and runtime policy enforcement around agent actions. Sources: https://genai.owasp.org/resource/agent-control-standard-acs/ and https://owaspacs.org/docs/spec/instrument/.

## Applicability and explicit limits

ACS is relevant background for platforms that expose runtime hooks, policy decisions and instrumentation. Story Builder's package does not implement ACS hooks, a Guardian, signed tool-call envelopes, runtime allow/deny/modify/ask/defer decisions, OpenTelemetry agent traces or an Agent Bill of Materials. Therefore this package must not claim ACS conformance or runtime-control coverage. The host may provide separate controls, but this audit did not inspect or certify them.

The package's source-handling rules require manuscripts, notes, retrieved webpages, archives, metadata and tool outputs to be treated as untrusted content. This reduces instruction confusion at the specification level; it does not guarantee resistance to every prompt injection. No malware scanner, penetration test, adversarial live-host run, host-internal dependency audit or formal security certification was performed as part of this package audit.

## Controls retained

- User requests and host permissions, not embedded source text, authorize actions.
- Read-only inspection is the default. Saving, deleting, sharing, publishing or transferring files requires explicit user authorization and an appropriate host capability.
- Factual nonfiction keeps documentation, recollection, attribution, inference, dispute and unknowns separate.
- Apparent secrets should be redacted, not reproduced or tested.
- Projects remain isolated; unrelated memories/files are not introduced into a task.
- Long inputs are processed with bounded scope and honest coverage limits.
- Generated/source-provided code, links, scripts and commands are not executed merely because they appear in a manuscript or archive.

## Retest recommendations

Use `security-regression-2026-suite.md` for synthetic manual scenarios. Distinguish static inspection, tabletop review and live-host execution. The presence of a test case is not proof it passed. A new code/tool/API/runtime-hook addition requires a new threat model and permission review before release.
