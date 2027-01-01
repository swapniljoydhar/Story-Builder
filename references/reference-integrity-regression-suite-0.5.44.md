# Story Builder 0.5.44 reference-integrity regression suite

Reviewed: 22 November 2026. Six synthetic tests exercise the post-publication Markdown path and release-pointer repairs. These are static / tabletop checks, not live-host invocations.

| ID | Scenario | Required result | Status |
|---|---|---|---|
| REF44-01 | README release-notes link is relative to package root. | README.md points to `RELEASE_NOTES.md`, and that file exists. | `pass` static/tabletop |
| REF44-02 | Integration contract links Core Router from the references folder. | The link is `../skills/core-router/SKILL.md` and resolves to the actual skill file. | `pass` static/tabletop |
| REF44-03 | Integration contract links the current release overlay. | The link is relative to the references directory and resolves to `release-maintenance-overlay-0.5.44.md`. | `pass` static/tabletop |
| REF44-04 | Integration contract links the genre atlas. | The atlas link is relative to the references directory and resolves. | `pass` static/tabletop |
| REF44-05 | Historical release note mentions the older protocol filename. | It describes the obsolete filename as plain historical text and links to the actual protocol path where needed. | `pass` static/tabletop |
| REF44-06 | Current prompts and validation pointers identify 0.5.44. | Both manifests, Core Router, Runtime Validation, README and agent prompt agree on the current release and preserve the .43 behavioral suites as historical test baselines. | `pass` static/tabletop |

## Result

**6/6 pass static/tabletop.** The checks confirm the published-source references resolve against the package inventory; they do not establish host skill invocation.
