# Skill Reader Failure Diagnostic Runbook — Story Builder 0.7.4

This runbook isolates catalogue discovery, source retrieval, selection and execution failures. It does not reset the hosted reader or prove a backend cause.

## 1. Capture exact evidence

For each failing skill, record the exact URI copied from the live catalogue, plugin name/version/release, skill folder slug, frontmatter name, host surface, model, timestamp/timezone, exact error and any request/trace ID. Do not construct or rename URIs.

## 2. Run controls

| Test | Expected evidence |
|---|---|
| Core Router URI through normal reader | Success or exact error |
| Chapter Planner URI through normal reader | Success or exact error |
| One other ordinary Story Builder skill | Success or exact error |
| Same source paths through Plugin Creator reader | Success or exact error |
| Unrelated installed plugin skill | Success or exact error |
| Active package version/release | Confirmed or mismatch |

Use at least two non-router Story Builder skills. Keep results verbatim.

## 3. Interpret cautiously

- Catalogue works, several Story Builder reader calls fail, Plugin Creator returns those files and an unrelated reader works: the normal Story Builder reader path is suspect; a plugin namespace/source mapping issue is plausible.
- One URI fails: check exact slug, file path, frontmatter and catalogue identity before changing anything else.
- Active release differs: correct installation/version state first.
- Direct reads succeed but selection is hidden: mark selection `not_observable`.
- Selection is observed but the artifact ignores instructions: investigate routing or instruction conflict separately from retrieval.

A stale cache or registry is a hypothesis until the service team confirms it.

## 4. Escalation packet

```text
Plugin: Story Builder
Version / release ID:
Host surface / model:
Date and timezone:
Catalogue discovery:
Exact URIs tested:
Normal reader results:
Plugin Creator source-reader results:
Unrelated control and result:
Active version confirmed:
Request/trace IDs:
Impact:
```

Ask the host team to inspect the registered plugin namespace-to-skill-source mapping and relevant reader logs, and to confirm whether the active source was re-indexed. Do not publish cosmetic skill renames as a substitute for this investigation.

## 5. Maintainer boundary

A package update can normalize frontmatter, reduce entry complexity, fix paths and improve content. It cannot flush hosted caches, restart reader services, inspect hidden registry state or force re-indexing. Report any such issue as unresolved until the host confirms remediation.
