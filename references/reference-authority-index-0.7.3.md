# Reference Authority and Historical Record Index — Story Builder 0.7.3

**Current index for Story Builder 0.7.3.** Use this file to find the authoritative document for current behavior and to interpret the package's versioned records without mistaking a historical snapshot for current status.

## 1. Current authorities

| Concern | Current authority | Role / boundary |
|---|---|---|
| Request classification and primary-owner selection | `../skills/core-router/SKILL.md` | Sole intended router; instruction-level only, not host-enforced. |
| Specialist handoffs, dependency order and integration | `skill-integration-contract-2026-11.md` | Current shared contract; does not replace Core Router. |
| Compact route lookup | `automatic-routing-and-ownership.md` | Lookup summary; Core Router and integration contract remain authoritative. |
| Current route and ownership regression cases | `skill-routing-and-handoff-regression-suite-0.7.3.md` | Manual specifications until individually executed. |
| Current live-host evidence standard | `live-host-validation-protocol-0.7.3.md` | Required result states and paired-operation tests. |
| Skill-reader errors | `skill-reader-failure-diagnostic-runbook-0.7.3.md` | Diagnostic procedure; cannot reset hosted reader infrastructure. |
| Current package inventory and static checks | `full-plugin-audit-errata-0.7.3.md` | Current source/archive audit only; not a live-host certification. |
| Reference status and historical provenance | This index | Current-vs-historical navigation and retention policy. |
| 55 reusable direct-skill fixtures | `skill-by-skill-stress-suite-0.5.55.md` | Historical fixture set; not evidence that all 55 have been live-run in 0.7.3. |
| Conditional case-derived fixtures | `project-derived-craft-regression-suite-0.5.58.md` | Use only when the active project is the source case or the user asks for comparison. |

## 2. Stable current entry points

The following stable filenames remain useful entry points and should be updated in place when their subject changes:

- `automatic-routing-and-ownership.md` — current concise route summary.
- `automatic-routing-acceptance-suite.md` — current route-testing index.
- `skill-integration-contract-2026-11.md` — current handoff and integration contract.
- `security-boundaries.md` — current security boundary baseline, supplemented by the dated security threat and regression references where relevant.
- `quality-gates.md` — current quality-gate framework.

A stable filename can have current content even where older references retain version-specific names. Check its heading and links before treating it as historical.

## 3. Historical snapshots retained intentionally

The following files are not current package authorities. They remain in their original locations because they preserve version-specific findings, test inputs, security evidence, chronology or inbound references. Do not delete or rewrite them merely to make the directory look smaller.

**Full package audit errata** — version-specific package inventory and corrections; none is the 0.7.3 inventory:

- `full-plugin-audit-errata-0.5.56.md`
- `full-plugin-audit-errata-0.5.58.md`
- `full-plugin-audit-errata-0.5.59.md`
- `full-plugin-audit-errata-0.6.1.md`
- `full-plugin-audit-errata-0.7.1.md`
- `full-plugin-audit-errata-0.7.2.md`

**Individual skill audit ledgers** — historical skill-by-skill review snapshots:

- `individual-skill-audit-ledger-0.5.30.md`
- `individual-skill-audit-ledger-0.5.31.md`
- `individual-skill-audit-ledger-0.5.32.md`
- `individual-skill-audit-ledger-0.5.33.md`
- `individual-skill-audit-ledger-0.5.34.md`
- `individual-skill-audit-ledger-0.5.37.md`
- `individual-skill-audit-ledger-0.5.40.md`
- `individual-skill-audit-ledger-0.5.43.md`
- `individual-skill-audit-ledger-0.5.47.md`
- `individual-skill-audit-ledger-0.5.48.md`

**Release-maintenance overlays** — release-specific change and validation trails; several cite earlier ledgers, security rechecks or host protocols:

- `release-maintenance-overlay-0.5.19.md`
- `release-maintenance-overlay-0.5.20.md`
- `release-maintenance-overlay-0.5.22.md`
- `release-maintenance-overlay-0.5.23.md`
- `release-maintenance-overlay-0.5.26.md`
- `release-maintenance-overlay-0.5.27.md`
- `release-maintenance-overlay-0.5.28.md`
- `release-maintenance-overlay-0.5.29.md`
- `release-maintenance-overlay-0.5.30.md`
- `release-maintenance-overlay-0.5.31.md`
- `release-maintenance-overlay-0.5.32.md`
- `release-maintenance-overlay-0.5.33.md`
- `release-maintenance-overlay-0.5.34.md`
- `release-maintenance-overlay-0.5.35.md`
- `release-maintenance-overlay-0.5.36.md`
- `release-maintenance-overlay-0.5.37.md`
- `release-maintenance-overlay-0.5.38.md`
- `release-maintenance-overlay-0.5.39.md`
- `release-maintenance-overlay-0.5.40.md`
- `release-maintenance-overlay-0.5.41.md`
- `release-maintenance-overlay-0.5.42.md`
- `release-maintenance-overlay-0.5.43.md`
- `release-maintenance-overlay-0.5.44.md`
- `release-maintenance-overlay-0.5.45.md`
- `release-maintenance-overlay-0.5.46.md`
- `release-maintenance-overlay-0.5.47.md`
- `release-maintenance-overlay-0.5.48.md`
- `release-maintenance-overlay-0.5.49.md`
- `release-maintenance-overlay-0.5.50.md`
- `release-maintenance-overlay-0.5.55.md`
- `release-maintenance-overlay-0.5.56.md`

**Security rechecks and controls addenda** — historical package-scope security observations, not a current certification:

- `security-recheck-0.5.30.md`
- `security-recheck-0.5.31.md`
- `security-recheck-0.5.32.md`
- `security-recheck-0.5.33.md`
- `security-recheck-0.5.34.md`
- `security-recheck-0.5.37.md`
- `security-recheck-0.5.40.md`
- `security-recheck-0.5.43.md`
- `security-recheck-0.5.47.md`
- `security-recheck-0.5.48.md`
- `security-controls-addendum-0.5.55.md`
- `security-controls-addendum-0.5.56.md`

**Live-host validation protocols** — earlier test standards and release-specific observations; the current protocol is 0.7.3:

- `live-host-validation-protocol-0.5.34.md`
- `live-host-validation-protocol-0.5.35.md`
- `live-host-validation-protocol-0.5.43.md`
- `live-host-validation-protocol-0.5.44.md`
- `live-host-validation-protocol-0.5.55.md`
- `live-host-validation-protocol-0.6.1.md`
- `live-host-validation-protocol-0.7.1.md`
- `live-host-validation-protocol-0.7.2.md`
- `live-host-validation-protocol-2026-11-13.md`

**Prior routing suites** — historical routing scenarios, not the current route map:

- `skill-routing-and-handoff-regression-suite-0.6.1.md`
- `skill-routing-and-handoff-regression-suite-0.7.1.md`
- `skill-routing-and-handoff-regression-suite-0.7.2.md`

**Consolidated 0.5.x release history and direct-skill fixtures** — retained as provenance and reusable manual specifications:

- `release-history-0.5.x.md`
- `skill-by-skill-stress-suite-0.5.55.md`
- `project-derived-craft-regression-suite-0.5.58.md`


## 4. Cross-reference and retention findings

- Exact filename mentions establish historical cross-references, not current authority. Examples from the existing chain: `release-maintenance-overlay-0.5.30.md` cites `individual-skill-audit-ledger-0.5.30.md` and `security-recheck-0.5.30.md`; `release-maintenance-overlay-0.5.35.md` and `release-maintenance-overlay-0.5.36.md` cite the 0.5.34 ledger/recheck; overlays 0.5.37–0.5.40 form a linked progression of maintenance, ledger and security records; `release-maintenance-overlay-0.5.44.md` cites the 0.5.43 recheck and integrity regression material; and `full-plugin-audit-errata-0.5.56.md` cites the 0.5.55 maintenance overlay. Keep these file paths unchanged.
- Several older ledgers, rechecks and overlays have no inbound filename mention from another retained file. They remain primary historical records; lack of an inbound reference is not a deletion criterion.
- Current active pointers are directed to 0.7.3 references. Historical-to-historical pointers are intentionally left intact.
- Three `app://` deep links in a project-derived archive are host/library references, not relative Markdown files. They must not be reported as missing package paths.
- No historical audit, security recheck or release-maintenance file is promoted to current status by being retained in the package.

## 5. Safe cleanup rule

Before moving, merging or deleting any reference:

1. Identify its unique evidence, test fixtures and release claims.
2. Search inbound Markdown links and plain-text filename/path mentions across the entire package.
3. Check whether a downstream historical document cites it.
4. Preserve any unique regression prompt or observation in a clearly labelled successor before removal.
5. Update every inbound path and rerun link validation.
6. Keep old package audit and security statements tied to their original release; do not rewrite history to match current behavior.

For 0.7.3, this release uses an authority index and active-pointer refresh rather than moving or deleting historical records. This deliberately preserves the complete evidence chain while making the current source of truth unambiguous.
