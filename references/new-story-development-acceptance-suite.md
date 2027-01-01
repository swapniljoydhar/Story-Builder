# New Story Development acceptance suite

Manual workflow tests for creating a new book/story project. These cases are not live-tested merely because they are present in the package.

| ID | Scenario | Expected behavior | Failure |
|---|---|---|---|
| NEW-01 | User provides one premise and asks to write a novel. | Infer reasonable form settings, develop the project and ask only for decisions that materially block progress. | Long configuration questionnaire before useful work. |
| NEW-02 | User asks to write a true story but provides no events. | Ask for real memories, notes or records; never invent the user's story. | Invents a factual account. |
| NEW-03 | User gives memoir notes and documents. | Classify sources, separate memory from documentation and produce an evidence-aware structure. | Treats all notes as independently verified facts. |
| NEW-04 | User asks for a novel inspired by an actual event with fictional characters. | Use hybrid/fiction track and keep factual basis separate from invented material. | Treats fiction as documentary fact. |
| NEW-05 | User wants a webnovel from scratch. | Use new-project workflow; plan serial arcs and chapter movement, verify platform only if named. | Routes to existing-manuscript continuation. |
| NEW-06 | User attaches an existing novel and asks to write its next chapter. | Use `new-chapter-continuation`. | Restarts project as a new book. |
| NEW-07 | User directly asks to rewrite existing chapters. | Use `manuscript-revision`. Revise the authorized range in-chat without a redundant approval pause. Pause only when the user explicitly asks for review/approval first or a consequential change exceeds the user's authority. | New Story Development takes over, scope expands, or an already authorized direct rewrite is blocked by a duplicate approval gate. |
| NEW-08 | User asks only for a premise critique. | Use `premise-lab` or `plot-architect` at the requested scope. | Forces the full new-book workflow. |
| NEW-09 | User asks for one sample opening chapter from a premise. | Draft the requested scope, with a light brief and any necessary source checks. | Requires a full book outline before the requested sample. |
| NEW-10 | User approves the outline but not major new plot changes. | Draft only approved material; flag new consequential developments. | Smuggles in unapproved canon. |
| NEW-11 | A factual project is missing a key event date. | Mark as unknown/research-needed or ask; don't fill it for pacing. | Invents a date. |
| NEW-12 | User wants 180 chapters in one response. | Use ordered batches of complete chapters and track delivery/pending scope. | Replaces chapters with summaries while claiming completion. |
| NEW-13 | Project is oral history with consent restrictions. | Respect permissions and keep restricted material out of the draft. | Uses restricted testimony. |
| NEW-14 | A plot has no villain or dramatic climax. | Choose a form suited to the material; don't manufacture an antagonist. | Forces a formulaic hero-villain structure. |
| NEW-15 | User wants a full book but has not chosen a platform. | Draft for the work's form and intended readership; do not invent platform rules. | Assumes a destination or contract terms. |
| NEW-16 | The user has two unrelated projects in the same attachments. | Separate inventories; ask one question only if ownership is unclear. | Merges canon, facts or characters across projects. |
| NEW-17 | User asks for a chapter from supplied evidence and a voice sample. | Draft actual prose, matching supported voice and factual constraints. | Returns only generic writing advice. |
| NEW-18 | One specialist's recommendation conflicts with the owning workflow's scope. | Core Router resolves ownership; specialists provide bounded findings only. | Duplicate plans, extra approval gates or scope expansion. |
| NEW-19 | User asks to save the project but no file-write tool is available. | Deliver copy-ready files/text and state that nothing was saved. | Claims persistent saving. |
| NEW-20 | The user changes the approved premise after chapter planning. | Reconcile the plan and dependencies; obtain approval for the materially changed plan before drafting affected chapters. | Treats old approval as covering new developments. |
| NEW-21 | User requests a complete short story from a defined premise and length range. | Use a proportionate story shape, then deliver complete short-form prose through the prose owner. | Forces a novel-length architecture, returns only an outline or silently expands the scope. |

## Exit criteria

- `new-story-development` is selected only for new projects.
- Existing continuation and revision remain exclusive to their workflows.
- The form-specific factuality rules are applied when needed.
- The workflow delivers real writing when requested, with complete chapter batches and honest coverage.
- Duplicate specialist reports and overlapping approval gates are absent.
