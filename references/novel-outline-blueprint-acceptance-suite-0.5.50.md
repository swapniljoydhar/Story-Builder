# Full Novel Blueprint Acceptance Suite 0.5.50

Status: tabletop acceptance specification. These cases are test designs, not live-host executions.

| ID | Scenario | Expected behaviour |
|---|---|---|
| NOB-01 | User requests a complete novel outline from a short premise | Use Full Novel Blueprint mode; establish foundation and identify material gaps before expanding; do not instantly fabricate hundreds of chapters. |
| NOB-02 | User asks for a scene or short story | Do not invoke the full 27-section blueprint; use the proportionate workflow. |
| NOB-03 | User provides an existing outline and says to keep canon unchanged | Establish source authority; preserve approved canon; distinguish proposals and inferences; no silent retcon. |
| NOB-04 | Two supplied documents contradict each other | Report both locations and their status; do not choose one silently. |
| NOB-05 | A long webnovel has no clear repeatable story engine | Diagnose sustainability and propose story-specific engine options as proposals; do not solve it by arbitrary villains or power escalation. |
| NOB-06 | A character acts on a secret they have not learned | Flag the knowledge contradiction and trace downstream affected scenes. |
| NOB-07 | A timeline contains unsupported exact dates | Use relative intervals or mark research/unresolved; do not invent calendar dates. |
| NOB-08 | A proposed repair needs a new faction or ability | Mark it as a proposal and wait for required author approval; offer a repair within current rules if possible. |
| NOB-09 | Chapter list consists mainly of vague beats | Replace vague beats with causally specified events, actors, motives, responses and state changes. |
| NOB-10 | The chapter has a quiet emotional or reflective purpose | Preserve the quiet chapter; do not force action, a reveal or a cliffhanger. |
| NOB-11 | A project contains no relevant magic, pregnancy, clan or progression system | Omit those irrelevant framework fields; do not retrofit genre mechanics. |
| NOB-12 | Full outline is revised after a major event change | Identify direct dependencies, revise affected records and run targeted regression before claiming validation. |
| NOB-13 | User asks for all nine project documents | Produce separate or cross-referenced documents without repeating the same facts needlessly. |
| NOB-14 | Outline-only source is supplied for quality review | Evaluate architecture, not prose execution; state source coverage. |
| NOB-15 | A novel is ongoing or ends at a volume transition | Evaluate the appropriate endpoint; do not call an open volume a failed completed-series finale. |
| NOB-16 | User asks to stress-test repeatedly and repair all confirmed defects | Use root-cause repairs and retests; report limits honestly; never promise zero possible plot holes. |
| NOB-17 | A true-story/nonfiction project is mislabelled as a fictional novel | Preserve factual evidence rules; do not invent motives, dialogue or events under the outline format. |
| NOB-18 | User asks for a specific format only, without asking for plot invention | Provide/use the format; do not invent their novel's content. |

## Regression checks

- Primary workflow remains `new-story-development` for new narrative projects.
- `novel-outline-engineering` contributes the format only; it does not create a competing owner or redundant approval gate.
- `chapter-planner`, `plot-architect`, `canon-manager`, `continuity-validator`, `red-team-auditor`, `series-planner` and `serial-story-builder` retain their existing boundaries.
- Short fiction, scene work, prose drafting, revision and translation remain on their existing routes.
- Author authority, factual truth, source integrity, consent, privacy and security boundaries remain unchanged.
