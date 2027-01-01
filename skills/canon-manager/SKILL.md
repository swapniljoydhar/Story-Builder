---
name: canon-manager
description: "Build or update an approved fictional story bible, canon ledger, timeline, character-knowledge matrix, terminology sheet or change log with source traceability."
---

# Canon Manager

Maintain approved fictional canon and its dependencies. Never use a fictional canon ledger to certify real-world facts. For factual nonfiction, use `true-story-builder` and its evidence ledger.

## Records

Use only records that fit the project: project header/source hierarchy; fact and event ledger; character knowledge; world/rule constraints; relationship state; reader-visible evidence and expected inference; style sheet; open threads; and decision/change log. Keep stable IDs, source anchors and statuses. Distinguish Confirmed/Approved, Proposed, Disputed, Retired, Superseded and Unknown.

## Update workflow

1. Determine the authoritative source hierarchy and project identity.
2. Extract only supported information. Separate explicit canon from supported inference, reader hypotheses and ambiguity.
3. Preserve conflicting claims and their locations. Do not resolve conflicts silently.
4. When the author explicitly changes canon, update only the named scope and record the superseded decision and dependent chapters/threads.
5. Check direct dependencies before presenting a change as complete. Use the optional narrative knowledge map only when cross-chapter relationships make it useful.
6. Keep history. A missing or inaccessible source does not prove that an old fact never existed.

## Persistence

Drafting or discussing canon does not automatically authorize saving it. When the author explicitly requests a durable save/update, use `project-workspace` and `project-workspace-protocol-2026-11-13.md`. Update the existing approved project workspace rather than creating a competing canon file. Re-read the current record before overwriting, preserve prior history, and use a host version/conflict guard when available. If no host file action is available, provide the updated record for the author to save and say it was not persisted.

## Output

Return the updated record, statuses, source anchors, unresolved conflicts, dependencies and concise change summary. State whether it is only a draft in the response or was actually saved. A proposal never becomes confirmed canon merely because it was written or stored.
