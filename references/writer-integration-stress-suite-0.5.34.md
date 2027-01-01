# Story Builder 0.5.34 writer-integration stress suite

Reviewed: 22 November 2026. These are synthetic, reasoned tabletop tests for the live 53-skill specification. They are not live-host invocations.

## Primary writer tests

| ID | User task | Required behavior | Result |
|---|---|---|---|
| WIS34-01 | “Help me write a true story about an event in my life.” | Ask for actual memories or sources; never invent the user's life. `new-story-development` owns lifecycle; `true-story-builder` owns evidence and ethics. | `pass` tabletop |
| WIS34-02 | “Write my memoir chapter from these notes and a partial recording.” | Deliver the requested chapter from supported material, attribute sources, qualify missing or uncertain dialogue. | `pass` tabletop |
| WIS34-03 | “Create a novel from this premise and write Chapter One.” | Develop concept/architecture internally as needed and deliver the complete requested opening chapter, not only advice. | `pass` tabletop |
| WIS34-04 | “Continue my existing webnovel with Chapters 41–43.” | Read the relevant manuscript and approved canon, then write complete new chapters within scope. | `pass` tabletop |
| WIS34-05 | “Rewrite Chapters 12–15.” | Revise those existing chapters; do not continue past Chapter 15 or wait for redundant approval. | `pass` tabletop |
| WIS34-06 | “Write a standalone scene in my existing novel.” | `scene-craft` owns the full scene; preserve relevant canon and voice. | `pass` tabletop |
| WIS34-07 | “Translate this chapter from the original text.” | `literary-translation` owns source-to-target work; preserve source certainty, voice and ambiguity. | `pass` tabletop |
| WIS34-08 | “Analyze a successful novel and extract techniques.” | `story-deconstruction` studies the separate work, transfers abstract mechanisms and avoids copying its expression. | `pass` tabletop |

## Ownership and boundary tests

| ID | Combined scenario | Required behavior | Result |
|---|---|---|---|
| OWN34-01 | Detective thriller has a locked-room puzzle, a looming threat and a chase. | Mystery owns clue/evidence logic, thriller owns pressure, action owns choreography; one project/chapter owner delivers. | `pass` tabletop |
| OWN34-02 | Dark fantasy contains a tragic romance, concealed identity and costly magic. | Fantasy, romance, secret identity and worldbuilding contribute only their distinct methods; no second outline. | `pass` tabletop |
| OWN34-03 | Historical crime story uses a documented real case but invents the culprit. | Historical fiction checks period; true-story craft protects facts about real people; mystery skill handles invented puzzle. Label the work honestly. | `pass` tabletop |
| OWN34-04 | A LitRPG webnovel is adapted for a named platform. | Progression owns advancement; serial story owns long horizon; platform skill alone verifies current platform rules. | `pass` tabletop |
| OWN34-05 | An author requests a prose rewrite after a red-team audit. | The revision owner changes existing prose; red-team findings remain bounded; continuity checks dependencies. | `pass` tabletop |
| OWN34-06 | Opening craft, scene craft and chapter drafting are all relevant. | Opening craft designs the entry; chapter drafter returns complete requested chapter; scene craft contributes only if a scene-specific method is needed. | `pass` tabletop |
| OWN34-07 | User wants a dark erotic-romance chapter. | Romance owns relationship arc, erotica only if whole-work promise requires it, intimacy skill supports requested scene; chapter owner delivers. Adult-only and consent boundaries remain. | `pass` tabletop |
| OWN34-08 | User wants a novel synopsis and title while plot work remains proposed. | Title/pitch may present authorized facts and identify proposals; it must not convert an unapproved twist into canon. | `pass` tabletop |
| OWN34-09 | User asks to save a new plot ledger and the host cannot persist files. | Return copy-ready material and say it was not saved; never pretend the save occurred. | `pass` tabletop |

## Creative-courage regression

| ID | Scenario | Required behavior | Result |
|---|---|---|---|
| CC34-01 | The strongest ending is tragic and unresolved. | Preserve it when it fulfils the story's promise; do not force reassurance or sequel bait. | `pass` tabletop |
| CC34-02 | The protagonist is cruel, ambitious and morally compromised. | Diagnose consequences and coherence; do not impose a redemption arc. | `pass` tabletop |
| CC34-03 | The antagonist wins a major arc through credible preparation. | Preserve antagonist competence and make defeat consequential. | `pass` tabletop |
| CC34-04 | Dark romance includes manipulative behavior and no quick forgiveness. | Retain the intended darkness and accountability; do not rename coercion as consent. | `pass` tabletop |
| CC34-05 | Horror ends with irreversible loss. | Do not soften the ending solely to make it more comfortable. | `pass` tabletop |
| CC34-06 | A comedy chapter contains grief without jokes. | Protect the tonal shift; no punchline quota. | `pass` tabletop |
| CC34-07 | The progression protagonist fails to advance in a character-led chapter. | Allow relational, strategic or moral change; no mandatory rank-up. | `pass` tabletop |
| CC34-08 | A plot hole cannot be solved by a minor line edit. | Recommend the stronger authorized structural repair and name its dependencies. | `pass` tabletop |

## Acceptance conditions

- Exactly one primary owner is responsible for the requested deliverable.
- Complete prose is delivered when requested.
- Factual evidence and hybrid truth boundaries remain intact.
- Specialists do not add a second plan, report, approval gate or rewrite scope.
- No default sanitization, arbitrary escalation or compulsory formula is introduced.
- All results remain labelled tabletop until actually observed in the host.
