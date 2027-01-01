---
name: project-workspace
description: "Initialize, resume or explicitly update a narrative project's persistent Markdown records using only host-provided file/library capabilities and clear author authorization."
---

# Project Workspace

Manage durable project records as ordinary Markdown files. This is a **skills-only, file-based protocol**. It does not provide an MCP server, database, API, filesystem watcher, automatic sync or background process.

## When to use

Use only when the author asks to create, save, update, resume or organize persistent project records, or when an existing approved workspace is explicitly designated as the current project authority. Do not save conversation details automatically.

## 1. Establish the workspace

1. Identify the project and exact destination from user instruction or an existing approved workspace.
2. Use the host's currently available file/library tools only when they support the requested action. Do not invent tool names or assume a connector exists.
3. Inspect the destination and existing project index before creating or replacing records. Preserve unrelated files.
4. If no persistent file action is available, provide complete copy-ready Markdown and state clearly that no file was saved.
5. Never place a manuscript in an external workspace or service unless the user explicitly authorizes that specific transfer.

## 2. Recommended record set

Create only the records needed by the project. A compact long-form fiction workspace may use:
- `PROJECT_INDEX.md`: project identity, language, genre, current manuscript/plot authorities, version policy and links to project records.
- `SOURCE_REGISTER.md`: exact filenames/versions, source role, authority, coverage and unresolved conflicts.
- `CANON_LEDGER.md`: approved fictional facts, IDs, statuses and source anchors.
- `TIMELINE.md`: dated/ordered events, duration, location, participants and consequences.
- `CHARACTER_KNOWLEDGE.md`: who knows, suspects, believes falsely or does not know each fact, and when/how they learned it.
- `OPEN_THREADS.md`: plants, clues, promises, planned payoffs, deadlines and status.
- `RELATIONSHIP_STATE.md`: central relationships, leverage, obligations, boundaries and changes.
- `STYLE_GUIDE.md`: POV, tense, voice anchors, terminology, language and deliberate conventions.
- `READER_MODEL.md`: only reader-visible cues, established reader knowledge, expected inferences and open questions. Keep hypotheses separate from canon.
- `DECISION_LOG.md` and `CHANGE_LOG.md`: author decisions, superseded choices, files changed, dependencies and checks run.

A factual nonfiction workspace should instead use the evidence/recollection records owned by `true-story-builder`; do not call them fictional canon. Hybrid projects keep factual and invented layers separate. Do not create every file for a small project.

## 3. Authority and source rules

Use the author's current explicit decision and declared source hierarchy. A filename, file size, timestamp or self-declared “master” label does not establish authority by itself. Preserve competing claims until the author or evidence resolves them.

Every material record should carry stable project-scoped IDs where useful, source anchors, status and last-reviewed version. Suggested status values:
- Fiction: `approved_canon`, `proposed`, `reserved`, `disputed`, `retired`, `superseded`, `unknown`.
- Factual nonfiction: use the evidence statuses from `true-story-builder`, such as `documented`, `corroborated`, `attributed`, `firsthand_memory`, `approximate_memory`, `inference`, `disputed`, `unknown`, `reconstructed` or `fictionalized`.
- Coverage: `full`, `partial`, `stale`, `unavailable`.

Never promote assistant-generated summaries, an inferred relationship, a reader hypothesis or a saved proposal into canon/evidence automatically.

## 4. Safe update sequence

1. Re-read the current file(s) and confirm the project/version.
2. Identify exactly which records are affected and which remain unchanged.
3. Stage the new text without deleting the prior history.
4. Check IDs, source anchors, links, chronology, authority, status and direct dependencies.
5. Use a host version/conflict guard when available. If the source changed during preparation, reread and reconcile rather than overwriting stale material.
6. Save only the explicitly authorized files. Do not delete, move, share or overwrite unrelated project content.
7. Read back the saved file when the host allows and verify the reported final path/version.
8. Record the change and checks actually performed.

If a source reread is incomplete, keep old dependent entries marked stale. Never replace a complete record set using partial source coverage. If an update fails, leave the existing saved state intact and return the staged content as unsaved.

## 5. Project resume

On resume, inspect `PROJECT_INDEX.md` and the declared current authority files. Confirm whether their versions match the current manuscript and plot documents. Mark records stale when dependencies have changed. Use them to navigate, then reopen original sources for material claims and exact prose. Do not load every chapter merely because the project has many chapters.

## 6. Output contract

Report:
- project and exact files inspected;
- records created/updated and their status;
- exact path and version only when confirmed by the host;
- source coverage and conflicts;
- checks performed and unverified dependencies.

Use the phrase “drafted, not saved” when the host cannot persist the file. This skill coordinates existing host file capabilities; it does not add new file tools or promise automatic persistence.
