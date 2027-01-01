# Skill Reader Failure Diagnostic Runbook — Story Builder 0.7.3

**Purpose:** isolate catalogue discovery, source retrieval, request-time selection and skill execution when Story Builder skills show an internal reader error. This is a diagnostic procedure, not a cache-reset tool. The package has no control over the hosted skill-reader service, registry mapping or cache.

## 1. Do not conflate the failure stages

| Observation | What it supports | What it does not prove |
|---|---|---|
| Skill appears in catalogue | Discovery works for that identity | Source retrieval or execution works |
| Packaged `skills/<slug>/SKILL.md` exists and parses | Local archive contains a plausible source file | Host points its URI to that source |
| Plugin Creator source reader returns the file | One source-inspection path can read the file | The normal skill reader can resolve the same source |
| Normal skill reader returns `Internal error` | That retrieval path failed for the tested URI/time | The host never selected the skill for an ordinary task |
| Skill is visible in task telemetry | Selection evidence for that task | Correct execution or complete output |
| Correct artifact is produced without telemetry | Artifact quality for that prompt | Which skill was selected or whether Core Router ran |

## 2. Reproduce with exact identities

For each attempt, capture the exact skill URI copied from the host catalogue. Do not construct, rename or guess a URI. Record:

- plugin display name, stable package name and version;
- plugin/release identifier if the host exposes one;
- skill directory slug and frontmatter `name`;
- exact catalogue URI;
- timestamp with timezone, host surface and model;
- exact error text and any request / trace identifier exposed by the host;
- whether the same file can be read through the plugin source-inspection tool;
- whether catalogue discovery still succeeds.

Never include access tokens, credentials, private manuscript text or unrelated personal information in an escalation.

## 3. Run controls

Use this comparison matrix and preserve the results verbatim:

| Test | Example | Result to record |
|---|---|---|
| A — Core Router | `core-router` URI copied from catalogue | success / exact error |
| B — ordinary Story Builder skill | `chapter-planner` or `chapter-drafter` URI copied from catalogue | success / exact error |
| C — another Story Builder skill | `runtime-validation` URI copied from catalogue | success / exact error |
| D — plugin source reader | Read the exact corresponding `skills/<slug>/SKILL.md` through the plugin's source inspection path | success / exact error |
| E — unrelated control plugin | Read a known-good skill URI from another installed plugin | success / exact error |
| F — package validation | Check the active version, manifest, path, frontmatter and archive identity | pass / fail |

Use at least two non-router Story Builder skills. A failure limited to one URI suggests a narrower identity/path issue; failures across multiple Story Builder skills while a control plugin succeeds are consistent with a plugin-specific source-resolution problem. This pattern is diagnostic evidence, not proof of a particular backend implementation.

## 4. Interpret the pattern carefully

- **Discovery succeeds; direct reads fail across several Story Builder skills; source inspection succeeds; unrelated control reads succeed:** package files appear present, while the normal Story Builder reader path remains suspect. Escalate the plugin namespace/source mapping with the exact URIs and control results.
- **The active version differs from the uploaded version:** resolve the version/installation mismatch before interpreting source-reader behavior.
- **Only one skill fails:** compare its exact slug, catalogue identity, frontmatter name, and path; do not rename unrelated skills.
- **Catalogue discovery also fails:** treat this as a discovery/registration issue, not merely a read failure.
- **Direct reads succeed but selection is hidden:** record request-time selection as `not_observable`; do not infer failure or success from the reader test.
- **Selection is observed but output violates the skill:** investigate instruction conflict, skill boundary and prompt context; this is an execution defect distinct from source retrieval.

## 5. Escalation packet

Use this summary:

```text
Product/plugin: Story Builder
Package version:
Plugin/release ID (if exposed):
Host surface and model:
Timestamp and timezone:
Catalogue discovery: pass / fail
Exact skill URIs tested:
Normal skill-reader results (verbatim):
Plugin source-inspection results:
Unrelated control skill and result:
Active package version confirmed: yes / no
Local ZIP/package validation:
Observed request-time selection (if any):
Request/trace identifiers (if exposed):
Impact:
```

Ask the host team to verify the registered plugin namespace-to-skill-source mapping and reader logs for the supplied request/trace IDs, then confirm whether the active source was re-indexed. A cache or stale registry is one possible explanation, not an established fact unless the service team confirms it.

## 6. What a package maintainer can and cannot do

A maintainer can validate archive paths, manifest identities, skill frontmatter, relative references and version alignment; correct a genuinely malformed source; and publish an authorized package update. A package maintainer cannot use these Markdown files to flush a hosted cache, restart the reader service, inspect hidden registry state or force a backend re-index. Do not publish repeated cosmetic skill renames as a substitute for service-side diagnosis. Preserve a known-good release for rollback.

## 7. Current incident status

For Story Builder 0.7.3, static package checks are recorded in `full-plugin-audit-errata-0.7.3.md`. The previously reported cross-skill reader errors remain **reported but not independently reproduced or cleared by this archive build**. Request-time skill selection and execution remain **not verified** until the live-host protocol is run.
