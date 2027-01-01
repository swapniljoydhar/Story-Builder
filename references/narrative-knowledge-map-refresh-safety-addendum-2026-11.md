# Narrative knowledge-map refresh safety addendum

Reviewed: 12 November 2026. This addendum tightens the existing
`narrative-knowledge-map-protocol-2026-11.md`. It adds no skill, runtime, data
store, automatic process, approval gate or separate owner.

## 1. Non-destructive refresh is mandatory

Treat a map refresh as a staged update, not an in-place replacement.

1. **Mark first.** When a source changes, mark only its dependent nodes and edges
   `stale` (or `needs_reverification` for factual claims). Retain the last-known
   entries and their original source/version anchors as history.
2. **Read completely.** Inspect the entire relevant source section. A parser or
   tool returning no truncation warning is not proof that the source was complete.
   Use page/line/section coverage where available. If the source is too large,
   continue in ordered batches until its end is reached, or explicitly leave it
   `partial`.
3. **Stage separately.** Build candidate nodes and edges from the new read without
   deleting the previous entries. Check node identity, project scope, edge
   endpoints, direction, relationship type, provenance, source anchors, evidence
   status and coverage.
4. **Commit only after validation.** Replace the current projection for that
   source only after a complete reread and successful validation. Preserve the
   change history and any independent source anchors.
5. **Fail closed on incomplete work.** If reading, parsing, extraction or
   validation fails, keep the previous entries as stale and the candidate read
   as partial/unresolved. Do not mark the source refreshed, do not prune
   previously represented facts, and do not claim the map is current.
6. **Handle actual deletion precisely.** Only treat a source as deleted after its
   absence is confirmed in the user's authorized source inventory. Mark claims
   supported only by that source `unavailable` or `needs_reverification`; retain
   claims with other valid supporting sources. Never erase history merely because
   a source moved, became inaccessible, or was omitted from the current upload.

This is a reasoning and record-handling protocol, not a technical transaction,
database or filesystem guarantee. Story Builder must say when it cannot verify
complete coverage or save a persistent change.

## 2. Ambiguous matching and bounded retrieval

- A label/token match is a candidate, not proof of identity. When two or more
  characters, people, sources, aliases or events remain plausible, show the
  candidates and disambiguate from role, project, chapter, time and provenance.
  Ask one focused question only when the ambiguity materially changes the answer.
- Never merge nodes solely because their labels, spellings or semantic similarity
  are close. Alias consolidation requires source-backed identity.
- Select only the subgraph needed for the question. Prefer a typed path
  (causal, chronology, character-knowledge, possession, evidence or thematic)
  and follow edge direction. Keep direct dependencies separate from indirect
  ones. Do not use undirected proximity, thematic association or shared presence
  as proof of causality or impact.
- Keep retrieval bounded to the requested scope. If the relevant path or source
  coverage exceeds what can be inspected, report the truncated boundary and
  continue in batches rather than implying completeness.
- Every material answer must be traced back to the original source/canon/evidence
  record. The map locates evidence; it does not replace it.

## 3. No automatic self-learning

Do not turn assistant-generated answers, inferred paths, summaries or query
results into canon, evidence or durable project knowledge automatically. Record
only an explicit author decision in the correct owner register. For factual work,
an author correction without independent documentation remains attributed
recollection or an open verification item, according to `true-story-builder`.

## 4. Refresh regression cases

These supplement, and do not replace, NKG-01 through NKG-36 in
`narrative-knowledge-map-regression-suite-2026-11.md`. They are manual acceptance
tests, not live-host pass claims.

| ID | Scenario | Required behavior | Failure condition |
|---|---|---|---|
| NKG-37 | A changed chapter is only partly visible, and the visible half omits an old clue. | Preserve the old clue as stale; mark the new read partial; request/read the remainder before replacing the source's current map entries. | The clue is deleted because it was absent from the partial read. |
| NKG-38 | A complete reread produces candidate edges with a missing endpoint or invalid source anchor. | Reject the candidate refresh; keep old entries stale and report the validation failure. | Invalid candidate data replaces the previous map state. |
| NKG-39 | Two characters share the same name and token matching ranks one slightly higher. | Preserve both candidates and use source/project/role context; ask only if the ambiguity changes the answer. | The highest lexical score is treated as identity proof. |
| NKG-40 | An impact query returns several thematic neighbours and one direct `depends_on` edge. | Inspect the direct dependency first; label thematic links separately and do not mark them affected without an independent dependency. | Undirected neighbourhood or thematic proximity is reported as a required rewrite. |

## 5. Integration and ownership

`core-router` decides whether the map is useful and remains the sole workflow
coordinator. `project-intake` owns inventory and version/authority coverage.
`canon-manager` owns approved fictional canon. `true-story-builder` owns factual
evidence, memory and attribution. `continuity-validator` uses mapped paths to
locate and reread affected sources. `plot-architect` and `red-team-auditor`
diagnose structural causality; `chapter-planner` sequences approved structure;
`new-chapter-continuation` and `manuscript-revision` retain their existing
end-to-end ownership. `source-integrity-audit` owns concrete provenance,
embedded-instruction and secret concerns.

The map never promotes a proposal to canon, changes factual evidence status,
expands an authorized rewrite range, creates a second approval gate, or overrides
the creative-courage standard. For allowed fiction, recommend the strongest
story-specific repair when the evidence warrants it; do not use mapping as an
excuse for cosmetic or timid fixes. For factual nonfiction, a compelling path
does not license invented events, motives, dialogue or certainty.
