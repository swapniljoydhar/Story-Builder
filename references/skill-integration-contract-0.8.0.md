# Skill Integration Contract — Story Builder 0.8.0

**Purpose:** Define responsibility boundaries after routing. This is a workflow contract, not an executable orchestration engine. The host controls which skill files are retrieved and selected.

## 1. Four distinct roles

| Role | Owns | Must not do |
|---|---|---|
| Core Router | Classify the requested operation and select exactly one primary owner | Choose the owner's specialist roster, execute the deliverable, supervise specialists, validate or integrate their findings |
| Primary workflow owner | Scope the work, decide needed support, direct bounded contributions, integrate, validate proportionately and deliver | Reroute the same request, create a competing owner, claim unavailable handoffs ran |
| Supporting specialist | One bounded method, finding, evidence check or craft contribution requested by the owner | Take over the project, expand its assignment, silently alter canon, route to another specialist or create a competing deliverable |
| Validator / QA specialist | Assess the defined artifact/range against explicit criteria and return findings | Silently rewrite or take over the owner's deliverable unless separately authorized and routed |

A focused specialist can be the primary owner when the user asks for a standalone deliverable within that specialist's remit. In that case, it owns the complete requested result rather than acting as support.

## 2. Workflow state model

`REQUEST → ROUTE → OWNER PREFLIGHT → CONDITIONAL SPECIALIST WORK → OWNER INTEGRATION → TARGETED VALIDATION → DELIVERY`

### Router stage

Core Router identifies operation, project state, scope, narrative/evidence contract and author authority. It selects one owner using `automatic-routing-and-ownership.md` and passes a compact handoff. It stops its own routing activity after this decision. It does not pre-plan specialist activation.

### Owner preflight

The owner confirms the exact deliverable, source hierarchy, inspected coverage, relevant canon/evidence, constraints, approval boundary and dependencies. It asks only for an essential missing detail or a consequential author decision. It does not reroute the same request.

### Conditional specialist selection

A specialist is justified only when all are true:

1. A concrete source or task issue falls within its remit.
2. It contributes a distinct method, evidence check, decision or craft capability not already covered by the owner.
3. Its contribution can be bounded and returned to the owner without creating a competing deliverable.

Choose the smallest sufficient set. Mention of a genre, character, relationship, action scene or system mechanic is not by itself a reason to activate a specialist. Specialist work may be sequential or parallel only where the dependencies and host capabilities permit it; do not claim either mode unless observed.

### Owner integration

The owner remains accountable. It compares specialist findings against the source and author authority, resolves contradictions, rejects unsupported suggestions, identifies unresolved disagreements, and makes only authorized changes. Specialist recommendations are not approved canon by themselves.

When findings conflict, resolve in this order: current explicit author instruction; approved canon/project decision; authoritative manuscript/source material; documented evidence and traceable records; disclosed inference; optional craft proposal. A later user instruction may supersede earlier author-level decisions within its stated scope. Never silently promote an inference or specialist preference into canon.

### Targeted validation

The owner selects checks proportionate to the task's risk, scope and requested standard. Do not run full novel QA after every chapter by default. Do not invoke a validator merely because it exists. A validator reports evidence and findings to the owner; the owner decides and implements any authorized corrections. Validation-only requests may route directly to the appropriate validator/QA owner.

### Delivery

The owner delivers the requested artifact, not merely a description of the process. It reports material source coverage limits, unresolved findings and which checks were actually completed. Do not replace prose with an outline unless the user asked for an outline or prose is blocked by a material source/authority issue.

## 3. Handoff packet

Every supporting-specialist request should carry only the information it needs:

- Project and narrative form.
- Exact question, task, range and expected return.
- Source authority and inspected coverage.
- Relevant canon, evidence, chronology or character knowledge.
- Voice, genre, platform and author constraints that affect the task.
- Dependencies, non-goals and prohibited changes.
- Whether the contribution is diagnostic, advisory or an authorized change.

The owner must not expose unrelated project material or send the entire manuscript when a bounded excerpt and direct dependencies suffice.

## 4. Specialist return contract

A specialist returns:

- The bounded finding, method, draft fragment or check requested.
- Evidence and source locations where available.
- Confidence, assumptions, missing data and uncertainty.
- Findings separated from suggestions; proposed changes separated from approved canon.
- Affected downstream dependencies and any required follow-up.

It does not reroute, initiate another specialist, expand the scope or claim authority over the final deliverable. If a second specialist becomes necessary, report the dependency to the owner; only the owner may decide whether to request it.

## 5. One-owner and non-recursion rules

- One requested deliverable has one accountable primary owner at a time.
- Core Router makes one route decision. The owner inherits it and does not invoke Core Router again, reclassify the same request or select a competing owner.
- The owner may coordinate bounded specialists. This is not permission for recursive specialist chains.
- A specialist's contribution does not transfer primary ownership.
- A reviewer, red-team auditor or validator remains read-only unless the user separately authorizes implementation and the appropriate constructive owner is selected.
- If two deliverables are genuinely separate (for example, revise old chapters and draft new chapters), maintain separate scopes and owners; do not collapse them into competing ownership of one deliverable.

## 6. Host truth and degraded operation

Skill instructions cannot force the host to retrieve or activate another skill. Distinguish these states:

- `available`: the host made the skill's instructions available for the task.
- `not_observable`: the host hides whether a skill was selected or loaded.
- `blocked`: required skill content or a required source could not be retrieved.
- `not_run`: a proposed validation/test was not performed.
- `inconclusive`: the evidence does not resolve the question.

A Plugin Creator source read proves that packaged source can be inspected; it does not prove normal skill retrieval or runtime activation. A plausible answer does not prove that a hidden specialist ran. If retrieval fails, state the limitation and use only instructions actually available; do not fabricate a handoff or claim a successful specialist contribution.

## 7. Completion standard

The primary owner is responsible for:

1. The requested output being complete within authorized scope.
2. Specialist contributions being relevant, bounded and non-duplicative.
3. Conflicts and uncertainty being handled explicitly.
4. Appropriate validation being completed or marked `not_run`/`blocked`.
5. No unapproved canon, source, manuscript or project changes.
6. No false claims about hidden selection, retrieval, delegation or execution.
