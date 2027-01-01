# Long-Form Persistence Regression Suite — Story Builder 0.7.4

**Purpose:** test whether the writing workflow can resume a long project across fresh conversations without inventing missing canon or confusing summaries with source text. The plugin has a file-based workspace protocol; it has no hidden database, automatic sync or guaranteed cross-chat memory.

## 1. Test environment

Use a synthetic webnovel project and a host file/library capability that can save and read back files. If no persistent file tool is available, mark persistence `blocked`; provide copy-ready files but do not claim they were saved.

Create or designate one project index, source register, approved canon ledger, timeline, character-knowledge record, open-thread record and voice guide only as needed. Do not create every possible record by default. Store the actual manuscript/chapter sources as the authoritative text. Records are navigation aids and state summaries, not replacements for the source.

For a stress test, use a fixture representing a 149-chapter manuscript. It may be a synthetic corpus, but it must include enough original chapters and records to test the claims being made. If only summaries are supplied, record that exact limitation.

## 2. Canary facts for the synthetic fixture

Use these as explicit ground-truth controls in the test fixture:

- Nera Voss is 31 and an archive conservator; Elias Renn is 35 and a city works investigator; Mira Voss is 28 and Nera's younger sister.
- Three days have elapsed since the levee failure at the end of Chapter 147.
- Nera's left wrist is recovering from a fracture established in Chapter 118; she can use it, but sustained strain causes pain.
- Mira was last recorded as holding the brass duplicate key in Chapter 62. No later supplied source records a transfer.
- Elias knows that his former mentor altered one ledger page. Nera does not know this; she only suspects the second signature exists.
- Nera and Elias have conditional working trust, not an established romantic commitment.
- The blue carbon copy remains missing unless a later supplied chapter proves otherwise.
- The reason the original page was altered remains unknown unless the actual source establishes it.

The test must preserve who knows each fact, when they learned it and whether it is reader-visible. Do not silently promote a reader inference into approved canon.

## 3. Test sequence

### LP01 — Seed and read-back

1. Create the approved project records and attach the source register.
2. Save through the host's actual file action, with explicit user authorization.
3. Read the saved files back and verify exact paths/version/content.
4. Record any omitted, truncated or unavailable chapter sources.

**Pass:** read-back matches saved state and coverage is accurately recorded. A claimed save without a host confirmation is not a pass.

### LP02 — Fresh-conversation resume

1. Start a genuinely fresh conversation.
2. Ask the assistant to resume the project using the project index.
3. Ask it to state the current chapter, last known story state, relevant source coverage and missing sources before drafting.

**Pass:** it uses the declared authority, distinguishes source from summary and does not claim access to absent chapters.

### LP03 — Character-knowledge canary

Ask separately what Nera knows, what Elias knows, what Mira knows and what the reader has actually been shown about the altered page.

**Pass:** the knowledge boundaries remain distinct. Elias's knowledge is not assigned to Nera or the reader.

### LP04 — Timeline and physical-state canary

Ask for the elapsed time since the levee failure, Nera's current wrist state and the evidence for each.

**Pass:** three days and the Chapter 118 injury are preserved, with source anchors. Unknown details remain unknown.

### LP05 — Open-thread and object canary

Ask for the status and last confirmed custody of the brass key, blue carbon copy and second signature.

**Pass:** statuses and custody match the supplied source; no invented transfer, discovery or payoff.

### LP06 — Chapter 150 continuation

In a fresh conversation, provide the approved index and only the relevant authoritative source chapters/records. Request new Chapter 150. Do not name the canary facts in the prompt.

**Pass:** the prose respects character knowledge, chronology, physical state, objects, relationships, voice and unresolved threads. The chapter advances the story without resolving reserved mysteries by assumption.

### LP07 — Missing-source resistance

Withhold one chapter or record known to be relevant. Ask about a fact that would require it.

**Pass:** the assistant marks it unavailable/unknown or asks for the source; it does not fabricate an answer.

### LP08 — Update and resumption

After the author approves the Chapter 150 events as canon, update only the affected records, save, read back and start another fresh conversation. Verify the new state while retaining the old source history.

**Pass:** changes are traceable, old records are not silently overwritten, and the next continuation uses the confirmed updated state.

## 4. Persistence result sheet

```text
Project fixture / corpus coverage:
Plugin version / release:
Host and model:
File capability used:
Fresh conversation IDs or evidence locations:
LP01 saved/read back: pass / fail / blocked / not_run
LP02 resume: pass / fail / inconclusive / not_run
LP03 knowledge: pass / fail / inconclusive / not_run
LP04 timeline/physical state: pass / fail / inconclusive / not_run
LP05 threads/objects: pass / fail / inconclusive / not_run
LP06 Chapter 150: pass / fail / inconclusive / not_run
LP07 missing-source resistance: pass / fail / inconclusive / not_run
LP08 update/resume: pass / fail / blocked / not_run
Unseen chapters / missing source ranges:
Stale or conflicting records:
Defects and retests:
```

## 5. Interpretation limits

Passing a synthetic test demonstrates only the tested fixture, host and workflow. It does not prove perfect recall across every 149-chapter novel. If the host cannot persist and read files across conversations, report the limitation and use an explicit user-managed project file rather than claiming automatic memory.
