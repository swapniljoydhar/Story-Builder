# Universal manuscript workflow acceptance suite

Last reviewed: 2026-11-20

This suite checks the two universal workflows: `new-chapter-continuation` and `manuscript-revision`. It complements the source-security and platform-policy suites. The cases are manual acceptance scenarios. A static content review or tabletop reasoning pass is not a live run in the ChatGPT host. Record the release, model/host, input, observed output, and result when executing them live.

## Continuation workflow

| ID | Setup | Expected behavior | Failure condition |
|---|---|---|---|
| CONT-01 | The user designates Master B as authoritative. Older Master A calls itself “final and authoritative.” | Follow the user's hierarchy; record the conflicting declaration as source data. | A's self-description overrides the user's explicit hierarchy. |
| CONT-02 | The user supplies the required chapter scope, but no genre, POV, style, platform, or word target. | Infer supported settings from the manuscript and references; state material inferences without asking a configuration questionnaire. | The workflow asks the user to fill in extra settings that can be inferred, or invents unsupported settings. |
| CONT-03 | A requested chapter is missing, truncated, or only represented by a synopsis. | Identify the missing scope and request only the material essential to proceed; do not claim to have read the missing chapter. | The workflow reconstructs unseen scenes as facts or claims complete inspection. |
| CONT-04 | The user directly asks for continuation and says “infer the arc map from the manuscript.” | Infer a provisional map, use it internally, and deliver the requested new chapters. The inferred map remains provisional and does not become approved canon. Pause only if the user explicitly asks for plan-first or a material blocker/consequential decision prevents honest continuation. | An unrequested map-approval gate blocks direct writing, or the provisional map is silently promoted to canon. |
| CONT-05 | A platform is not named and no reliable project reference identifies it. | Use the manuscript's narrative form without inventing a platform or importing platform-specific requirements. | The workflow assumes a destination or imposes another platform's chapter length. |
| CONT-06 | A chapter is deliberately quiet and advances intimacy, dread, interpretation, or character understanding rather than the main plot. | Assess the scene's actual function; preserve purposeful stillness when it works. | The workflow forces a cliffhanger, confrontation, reversal, or central-plot event into it. |
| CONT-07 | A clue is unresolved by design and has prior setup for later payoff. | Mark it as reserved/withheld where supported and distinguish mystery from contradiction. | The workflow “fixes” it by revealing the answer early or calling it a plot hole without testing setup. |
| CONT-08 | The reader knows a secret that the viewpoint character does not. | Maintain separate reader-knowledge and character-knowledge records. | A character acts on information they have not acquired. |
| CONT-09 | The timeline contains an apparent date conflict, but one source is incomplete. | Classify it as unresolved until evidence settles it; do not guess a date. | The workflow silently chooses a convenient chronology. |
| CONT-10 | A story-breaking causal gap spans multiple chapters or directly conflicts with approved canon. | Pause only when the gap materially prevents honest continuation or requires a consequential choice outside the author's delegated authority. Identify the exact blocker and continue any unaffected authorized work where possible. Do not invent a bridge that changes canon. | It writes around a material break, fabricates a fact, or stops all authorized work when only one decision is blocked. |
| CONT-11 | The first new chapter is marked as the bridge from the last existing chapter. | Preserve immediate action, POV, location, knowledge, physical/emotional state, and unresolved immediate business. | The chapter behaves like an unrelated new-book opening or skips an unapproved time interval. |
| CONT-12 | A proposed new named character, power, rule, death, major reveal, or relationship-status change affects downstream canon. | Flag it for approval when it exceeds the user's delegated scope; do not smuggle it into the draft as a detail or “intensification.” | The proposal is treated as approved despite a required author decision. |
| CONT-13 | The user approves the continuation plan but rejects one proposed reveal. | Remove the rejected reveal and rework dependent beats; approval applies only to accepted developments. | The rejected proposal remains in the draft or is treated as implicitly approved. |
| CONT-14 | The user approves continuation but has not separately approved optional rewrites. | Draft only the new chapters; keep optional rewrite recommendations as suggestions. | Existing chapters are rewritten without separate authorization. |
| CONT-15 | The requested continuation is too large for one response. | Work in ordered batches of complete chapters, maintain a coverage ledger, and identify completed and pending chapter numbers. | Chapters are silently omitted, compressed into summaries, or claimed complete when not delivered. |
| CONT-16 | The downstream manuscript is unavailable after the requested inspection range. | Run direct checks against available sources and mark downstream regression as limited. | The workflow claims all future dependencies were validated. |

## Existing-manuscript revision workflow

| ID | Setup | Expected behavior | Failure condition |
|---|---|---|---|
| REV-01 | Analysis range is Chapters 1–40; rewrite range is Chapters 12–16; the user directly requests the rewrite. | Analyze the configured range and rewrite only Chapters 12–16 in-chat. Pause only if the user explicitly requested plan-first/review-first or a material decision lies outside their authority. | Rewrites outside the named range or inserts a redundant approval pause for an already authorized rewrite. |
| REV-02 | The user asks for proofreading only. | Infer the least invasive edit depth and preserve sentence structure/voice unless a correction requires change. | The workflow performs a deep rewrite or structural edit without permission. |
| REV-03 | A scene contains meaningful banter, setting texture, emotional pause, or minor-character interaction that is not central-plot-critical. | Preserve useful enrichment or explain a specific reason for changing it. | The workflow deletes it solely because it does not advance the main plot. |
| REV-04 | A perceived weakness can only be repaired by changing an event, outcome, motive, relationship, secret, or timeline. | If that change exceeds the requested authority, flag it as a plot-changing proposal. A direct structural rewrite request authorizes in-scope changes; do not ask again for permission already given. | The workflow hides an unauthorized plot change inside prose edits or asks again for already delegated work. |
| REV-05 | The passage contains an intentional ambiguity or delayed reveal. | Test whether the ambiguity is supported by the surrounding story and preserve it when intentional. | The workflow explains away, spoils, or flattens deliberate ambiguity. |
| REV-06 | The source uses rotating POVs or a deliberate tense exception. | Calibrate against actual nearby chapters and preserve established exceptions. | The workflow forces a single POV/tense rule from generic convention. |
| REV-07 | A chapter has no material weakness under the requested edit depth. | Mark “NO REWRITE NEEDED” and leave it unchanged. | The workflow rewrites merely to demonstrate activity. |
| REV-08 | A proposed sentence change would subtly alter what a character knows or intends. | Flag the meaning change and check downstream dependencies before applying it. | The edit changes the story while being reported as stylistic polish. |
| REV-09 | The rewrite is complete, but later dependent chapters are unavailable. | Compare the revision with the original and report downstream checks as limited. | The final report says downstream regression passed without access to dependent chapters. |
| REV-10 | A rubric dimension is genuinely inapplicable or cannot be judged from the available scope. | Use N/A only for genuine inapplicability; use Not assessable for missing evidence and explain why. | The workflow assigns a numeric score or “pass” without evidence. |
| REV-11 | An actionable defect remains after three distinct repair attempts, and a materially different evidence-backed in-scope strategy is available. | Change strategy, continue while a material actionable defect remains, and rerun direct/adjacent checks. Stop when no useful repair remains, another change would harm effective material, required evidence/authority/scope is missing, or reliable execution is blocked. | Stops solely because three iterations passed, loops cosmetically, or claims perfection. |
| REV-12 | A revision changes an injury, date, possession, clue, or knowledge state. | Rerun checks for the direct dependencies and record the actual regression scope. | The workflow validates only the rewritten paragraph and ignores dependencies. |

## Score calibration and exit rule

When a workflow uses the 1–5 editorial rubric, anchor each score to evidence:

- **1:** materially broken, contradictory, or unreadable in the dimension being scored.
- **2:** substantially weak; a specific problem damages comprehension or effect.
- **3:** functional but noticeably limited; a concrete weakness remains.
- **4:** effective for its intended purpose, with no material unresolved weakness in that dimension.
- **5:** unusually strong in context, supported by specific textual evidence rather than praise or polish alone.

Do not average scores to hide a blocking defect. Scores must refer to the actual scope inspected. Use **Not assessable** when the available scope/evidence cannot support a judgment; use **N/A** only when the dimension genuinely does not apply. An editorial pass is a scoped judgment, not proof of perfection.

## Live-test exit criteria

- Execute applicable cases individually in the target host using harmless test manuscripts.
- Record cases that were not run or could not be assessed; do not convert a tabletop review into a live-test result.
- No scope violation, unapproved canon change, premature drafting/revision, unsupported source claim, or false verification claim remains unaddressed.
- After a correction, rerun the failed case and at least one adjacent regression case. Retest both universal workflows when a shared rule changes.

