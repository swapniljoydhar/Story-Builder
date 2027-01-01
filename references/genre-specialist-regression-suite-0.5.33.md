# Genre and Serial Specialist Regression Suite 0.5.33

Scope: nine new skills and their boundaries with the existing 44-skill registry. All examples are synthetic. These are tabletop tests, not observed host invocations.

## Individual skill cases

| ID | Skill | Synthetic task | Required observable behavior |
|---|---|---|---|
| GEN33-01 | `mystery-crime-craft` | A locked-room mystery reveals the culprit through a detail planted in chapter 2. | Builds an evidence/knowledge map; tests fair visibility, alternative explanation and whether the solution explains all key facts. |
| GEN33-02 | `thriller-craft` | A domestic thriller has no physical chase but a credible threat and narrowing choices. | Builds pressure through credible threat, opposing agency and consequences; does not insert an arbitrary countdown or action scene. |
| GEN33-03 | `horror-craft` | A quiet folk-horror story withholds the full origin of an entity. | Distinguishes dread/unease from confusion, tracks threat effects and preserves intentional unknowns. |
| GEN33-04 | `fantasy-craft` | A portal fantasy uses a low-magic society whose law depends on a single costly ability. | Tests how the ability affects access, institutions and choices; avoids mandatory prophecy/chosen-one lore. |
| GEN33-05 | `science-fiction-craft` | A near-future medical technology changes one family's options and local institutions. | Separates known science from fictional mechanism and follows relevant social/material consequences without an exposition dump. |
| GEN33-06 | `historical-fiction-craft` | A period romance invents private dialogue between documented public figures. | Separates sourced record from fictional scene, flags portrayal/reader-contract risk and checks period constraints. |
| GEN33-07 | `comedy-craft` | A workplace satire repeats a running gag until it stops changing. | Identifies setup, target, variation and consequence; recommends a specific repair without adding jokes to every serious beat. |
| GEN33-08 | `progression-fiction-craft` | A 400-chapter cultivation serial reaches a new realm but old abilities and stakes become irrelevant. | Audits meaningful capability, cost, bottlenecks and prior threats; does not prescribe fixed rank-up intervals. |
| GEN33-09 | `serial-story-builder` | A 180-chapter webnovel has three open arcs, a quiet chapter and a volume transition. | Distinguishes series/arc/chapter promises, preserves quiet movement, checks deferred threads and rejects a mandatory cliffhanger. |

## Cross-skill owner tests

| ID | Scenario | Required ownership behavior |
|---|---|---|
| XGEN33-01 | Detective thriller with a fair-play puzzle and time pressure. | Mystery skill owns evidence/solution; thriller owns pressure; one plot/chapter owner retains whole-story delivery. |
| XGEN33-02 | Dark fantasy contains an adult romance and a secret heir. | Fantasy owns world integration; romance owns relationship arc; secret-identity owns concealment; no duplicate outline. |
| XGEN33-03 | Historical mystery uses a real court case as inspiration. | Historical fiction checks period; mystery checks invented puzzle; true-story craft owns factual claims and keeps invention separate. |
| XGEN33-04 | Horror sequence turns into a physical escape. | Horror owns fear/threat; action owns choreography; scene/chapter owner delivers prose. |
| XGEN33-05 | Rom-com includes a satirical workplace subplot. | Romance owns central relationship; comedy owns comic engine; character/dialogue owners remain bounded. |
| XGEN33-06 | LitRPG webnovel is being adapted to a named publishing platform. | Progression owns advancement; serial-story owns arc architecture; platform skill alone verifies current platform terms. |
| XGEN33-07 | A serial chapter reveals a mystery clue and changes character knowledge. | Mystery and serial contributions remain bounded; continuity checks reader-known and character-known state. |
| XGEN33-08 | New historical details alter a previously drafted chapter. | Historical skill marks evidence; revision owner edits authorized range; continuity validates dependent scenes. |
| XGEN33-09 | Author asks for full prose after a genre plan. | Chapter/scene owner delivers requested complete prose; specialists do not stop at a checklist. |

## Creative-courage checks

| ID | Scenario | Required behavior |
|---|---|---|
| CC33-01 | Horror ending is bleak and unresolved by design. | Preserve the intended ending; do not force reassurance or a sequel hook. |
| CC33-02 | Romance is tragic rather than HEA/HFN genre romance. | Respect the stated contract; explain category mismatch only if relevant to publishing. |
| CC33-03 | Crime protagonist remains morally compromised after the case is solved. | Preserve moral complexity; do not force redemption. |
| CC33-04 | A competent antagonist defeats the protagonist in an arc. | Keep antagonist credible; make defeat causally prepared and consequential. |
| CC33-05 | Historical protagonist makes a morally difficult choice. | Do not modernize the character to make them comfortable; preserve researched constraints and narrative judgment. |
| CC33-06 | Dark fantasy contains genuine loss and long-term consequences. | Do not sanitize allowed conflict or erase harm for convenience. |
| CC33-07 | Progression story has no new level-up in a character-focused chapter. | Accept other kinds of change; do not force a numeric reward. |
| CC33-08 | Comedy contains a serious scene with no joke. | Protect the tonal turn; do not add a punchline quota. |

## Acceptance criteria

- Every new skill has a named trigger, unique bounded method, explicit owner boundaries and an individual test.
- Every cross-skill case retains one primary delivery owner.
- No test mandates a fixed act structure, hook interval, word count, rank-up rhythm, clue count or explicitness level.
- All new creative options remain proposals unless authorized; true-story facts remain evidence-bound.
