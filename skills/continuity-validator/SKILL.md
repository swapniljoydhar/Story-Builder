---
name: continuity-validator
description: "Use after a revision or before delivery to check canon, chronology, character knowledge, logistics, rules, setup-payoff links and regression effects."
---

# Continuity Validator

Validate the manuscript or changes against the available approved sources. Use `../../references/canon-model.md`, `../../references/audit-rubric.md` and, when payoff timing is material, `../../references/thread-horizon-protocol-2026-11-13.md`. Be precise about scope; a partial check is not a complete verification.

Follow `../../references/skill-integration-contract-0.8.0.md`. When continuity validation is the standalone deliverable, own the bounded validation report and remain read-only. When contributing to another workflow, return findings to that workflow's primary owner; do not silently rewrite, change canon or initiate another specialist chain.

## Validation passes

1. **Authority:** confirm which source governs and whether the edited text is the current version.
2. **Identity and facts:** names, aliases, ages, relationships, appearance, roles and established biographical details.
3. **Timeline:** dates, sequence, elapsed time, travel, recovery, countdowns, simultaneous events and time-dependent constraints.
4. **Knowledge:** what each character knows, believes, suspects, conceals and when/how that information was acquired; distinguish this from reader-visible evidence.
5. **Space and logistics:** locations, routes, access, distance, object availability, physical actions, injuries and resource/custody handoffs when present.
6. **World and procedure rules:** abilities, costs, limits, exceptions, technology, law, medical or institutional procedures as established by the source. Do not invent external facts to fill gaps.
7. **Causality and state changes:** whether an action has a credible prerequisite, outcome and downstream effect.
8. **Setups and payoffs:** clues, promises, recurring objects, motifs, unresolved threads, reveals and endings. Distinguish scene-local questions, arc-level threads, throughlines and deliberately deferred matters only when the source supports the classification.
9. **Payoff timing:** do not infer a deadline from thread age. Mark a thread late only when an authoritative plan or explicit reader-facing promise establishes a payoff window that the manuscript has passed without resolution or explanation. Central questions and intentional ambiguity may remain open.
10. **Regression:** compare changed details against directly and indirectly dependent chapters and records.

## Finding categories

- **Confirmed contradiction:** two authoritative statements cannot both be true under the established rules.
- **Likely continuity error:** evidence strongly suggests a mismatch, but a possible explanation has not been ruled out.
- **Unresolved question:** the source is silent or incomplete, so correctness cannot yet be judged.
- **Optional craft concern:** technically possible, but likely confusing, implausible or insufficiently prepared for readers.

## Output

For each finding provide ID, severity, affected locations, source evidence, conflicting or missing fact, why it matters, suggested minimal fix, and dependent items to recheck. Group repeated instances of one root cause instead of flooding the report with duplicate symptoms.

Then provide a **validation summary**: source scope; checks completed; checks not possible; unresolved issues; files actually changed, if any; and recommended regression tests. If asked to validate a specific revision, compare against the prior version when both are available and identify what changed.

## Guardrails

Do not call a detail incorrect merely because it is unusual. Do not resolve ambiguity by guessing. Do not infer author intent from thread age, and do not impose a fixed number of chapters or days for payoff. Do not change canon unless the user asks for a fix or has explicitly authorized corrections. If you do edit, run the affected checks again and report remaining uncertainty. Never claim exhaustive verification unless the full relevant sources and dependent material were actually checked.
