# Project canon and source-of-truth model

Use this model when inspecting or changing an existing manuscript. Treat it as a proposed default that the user can override for a project.

## Source hierarchy

1. Explicit, current user-approved canon decisions and change instructions.
2. The file or document explicitly designated as the current authoritative master.
3. Approved outlines, story bible entries, character sheets, timeline files, and other sources according to their declared authority.
4. Current chapter drafts and prior published/approved chapters, interpreted in light of the project's declared revision policy.
5. Superseded drafts, brainstorms, alternate versions, and abandoned notes. These are reference material, not governing canon, unless the user restores them.

Never choose the longest, newest-looking, or most detailed file as authoritative merely because of its size or appearance. Preserve the user’s project-specific hierarchy when one exists; the list above is only a default. If authority cannot be established, state the conflict and use the least destructive assumption only when work can safely proceed.

## Canon statuses

- **Confirmed**: explicitly approved or directly established in an authoritative source.
- **Proposed**: a possible change or a suggestion not yet approved.
- **Disputed**: sources conflict and the project authority does not settle the issue.
- **Retired**: explicitly superseded or removed. Preserve the record when history matters.
- **Unknown**: the source material does not establish the fact.

Do not silently turn proposed, disputed, or unknown information into confirmed canon.

## Fact record

When useful, record: stable ID; concise statement; status; source and exact chapter/page/section; date last confirmed; affected characters or systems; dependent chapters or events; notes on uncertainty; and decision history.

Example schema (illustrative, not a claim about a user's story):

```yaml
id: FACT-014
statement: "Access to the archive requires a second person's authorization."
status: confirmed
source: "Chapter 12, approved draft"
dependencies: [CH-31, CH-52, CH-79]
uncertainty: null
change_history: []
```

## Event record

For each consequential event, track: event ID; chapter/scene; relative or absolute time; duration when known; location; participants; prerequisites; outcome; information revealed; who learns it and when; objects/injuries/rules affected; and downstream dependencies. Keep unknown dates unknown. Do not invent timestamps to fill a table.

## Change procedure

1. Identify the requested change and whether it is a proposal or an approved revision.
2. Identify the facts, events, characters, rules, and chapters it touches.
3. Check the source hierarchy and note contradictions.
4. Make only the requested and necessary edits, unless broader authority was granted.
5. Update affected project records only when the relevant source can actually be edited.
6. Run targeted regression checks on dependent chapters and rules.
7. Report files changed, validations completed, open questions, and checks not possible.

If the working environment cannot persistently store a ledger, provide an exportable ledger or state that the update exists only in the response. Never imply durable memory or file modification without evidence.


## Additional records for complex projects

When the story needs them, maintain a dependency map linking chapter scenes to prerequisite facts, character decisions, rules, planted clues, later reveals, subplot turns and payoff scenes. Use stable IDs where practical so a proposed edit can be traced to its downstream effects.

Keep a separate list of project decisions and non-goals. A non-goal can forbid new systems, crises, antagonists, romance beats, secondary plots or sequel hooks. Treat these limits as active constraints during brainstorming and revision, not as optional preferences.

A file modification and a canon decision are different things. Saving proposed text does not by itself make that text approved canon. Record the status and decision authority explicitly.


## Creative intent and authorial decisions

For projects where generic solutions are a recurring risk, maintain a short, editable creative-intent record. It is not a claim about the author's biography or private experience. Record only decisions the writer supplies or approves:

- Intended reader experience and the story's primary genre promise.
- The premise's distinctive causal engine: the specific choices, constraints, social mechanisms, relationships or costs that drive this story.
- Character portrayal intentions: who changes, who remains stable, who stays opaque, which contradictions are deliberate, and which arcs may remain unresolved.
- Formal and stylistic commitments: POV, tense, distance, voice samples, recurring motifs, deliberate repetitions and tonal boundaries.
- Intentional ambiguities, withheld information, unreliable accounts and open questions that must not be “fixed” as contradictions.
- Non-goals: tropes, systems, subplots, character additions, plot devices or endings the writer has ruled out.

Treat this record as approved project guidance only when the writer confirms it. Do not invent autobiographical texture, opinions, cultural details or personal experience. A story becomes specific through its choices and consequences, not through fabricated claims about the writer.
