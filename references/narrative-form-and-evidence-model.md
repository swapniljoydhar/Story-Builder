# Narrative form and evidence model

This reference is the shared form-selection layer for `core-router`, `new-story-development` and factual/hybrid specialists. It prevents Story Builder from treating every story as a novel or every emotionally true narrative as a factual record.

## 1. Three primary tracks

### Factual nonfiction

The work is offered to readers as an account of real events or real people. Examples include memoir, autobiography, biography, oral history, reported narrative, case history and researched family history. Its narrative methods can be literary, but material factual claims must remain accountable to records, attribution or honestly identified recollection.

### Fiction

The work is an invented narrative, even when it draws on observed life, personal experience, historical periods, research or real-world inspiration. The writer controls invented events and character interiority within the approved project. Real-world facts used for setting, history, law, medicine, technology or actual people may still require verification.

### Hybrid / fact-inspired fiction

The work deliberately mixes source-supported reality with invention. Common forms include historical fiction, autofiction, dramatized biography and novels based on true events. The project must record which elements are retained facts and which are invented, compressed, combined or changed. Its title, blurb and author note should not promise documentary accuracy where that is not the work's actual form.

## 2. Default interpretation and ambiguity

- “True story,” “my life story,” “memoir,” “biography,” “oral history” or “this really happened” defaults to factual nonfiction unless the user clearly authorizes fictionalization.
- “Based on true events,” “inspired by my experience,” “turn this into a novel,” “change the people/dialogue/outcome” or “make a webnovel from it” may signal hybrid fiction. Clarify only if the reader-facing truth claim is materially unclear.
- A novel or webnovel can be emotionally authentic without being factually true. Do not confuse emotional truth, historical atmosphere or plausibility with proof that an event occurred.
- A memoir's uncertain memory does not automatically make it fiction. It does require honest treatment of uncertainty and reconstruction.
- A factual work can use literary structure without inventing events. Do not force a hero's journey, antagonist or neat climax when the lived material does not support it.

## 3. Evidence classes for factual nonfiction

Use descriptive categories, not false precision:

| Status | Meaning | Draft treatment |
|---|---|---|
| Verified/documented | A source directly supports the claim, with context checked | State with appropriate specificity and citation/attribution where needed |
| Corroborated | More than one sufficiently independent source supports it | State with source basis; note material disagreement |
| Attributed testimony | A named or appropriately protected source says this | Attribute the claim; do not silently make it objective fact |
| Firsthand recollection | The narrator says they remember or experienced it | Use the narrator's perspective; do not imply independent verification |
| Approximate/uncertain memory | Sequence, words, date or detail is not fully remembered | Qualify, paraphrase, summarize or leave the detail out |
| Inference/interpretation | A conclusion drawn from evidence | Label as interpretation; explain its basis |
| Disputed | Sources materially conflict or cannot be reconciled | Present the conflict or leave unresolved |
| Unknown/unverified | Available material does not establish the claim | Research, ask the author, omit or mark as open |
| Reconstructed | A scene is shaped from incomplete memory/records | Disclose the method where material; do not claim verbatim precision |
| Invented for fiction | An element is created or materially changed for a fictional work | Keep in the fiction layer; never label it factual nonfiction |

Status attaches to an individual claim or scene detail, not to an entire person or document. A source may support one fact while being unreliable for another.

## 4. Source classes and evaluation

Potential sources include original documents, contemporaneous records, recordings, photographs, letters, diaries, interviews, public records, archives, credible scholarship, published reporting, family testimony and the writer's own recollection. Evaluate author/creator, date, purpose, proximity, access, context, omissions, interests and corroboration. Primary sources are valuable, not infallible. A witness can be mistaken; an official record can be incomplete or self-serving.

Keep a source register with identifiers and precise locations. Never fabricate citations or imply that a source was opened when only a search snippet was available.

## 5. Dialogue, scene and time boundaries

- Exact quotations require a supportable basis. Where a speaker's wording is remembered approximately, paraphrase or identify it as remembered rather than presenting invented precision.
- Private thought and motive require a source or an attribution to the narrator's interpretation. Do not invent another real person's inner monologue.
- Do not silently merge several conversations, people, places or dates into one factual scene.
- Do not silently compress time or alter the order of events in a work offered as a factual account.
- If a publisher/genre allows a disclosed reconstruction, composite or time compression, record what was changed and how it will be disclosed. If the intended form does not permit it, choose another narrative method or classify as hybrid fiction.

## 6. Fiction canon is a different system

Fiction uses the author's approved canon, proposals, disputed facts, retired material, character knowledge, world rules and reader-visible evidence. These statuses describe what is true within the created work. They are not evidence that an equivalent real-world claim is true.

Historical fiction and other hybrids need two linked but distinct layers:

1. **Historical/source basis:** facts and research that constrain the setting or public events.
2. **Fictional layer:** invented characters, scenes, dialogue, motives, relationships, chronology changes or outcomes.

Do not mix the two ledgers or use fictional canon to support nonfiction assertions.

## 7. Workflow handoff

- `project-intake` identifies files, source roles and authority.
- `true-story-builder` owns factual status, source evaluation, memory, reconstruction and ethical representation.
- `plot-architect` owns story/narrative architecture.
- `chapter-planner` sequences an approved structure.
- `chapter-drafter` writes prose using the chosen track.
- `narrative-craft-audit` and `red-team-auditor` diagnose craft and structure in their existing scopes.
- `continuity-validator` checks chronology and dependencies after edits.
- `source-integrity-audit` handles security/provenance concerns, not truth evaluation by itself.

For project-wide lifecycle ownership, see `new-story-development`, `new-chapter-continuation` and `manuscript-revision`.
