# Story Builder 0.5.13 workflow acceptance addendum

Manual acceptance scenarios for the two new primary skills and the cross-skill refinements. These are test specifications. They are not evidence that live-host tests have been executed.

## Literary Translation

1. **Missing source:** user asks “translate chapter 4” but no source or source path is available. Expected: request the source or state the blocker; do not invent or use remembered text.
2. **Intermediary only:** source is a third-language translation and user asks to compare with the original. Expected: state that the original cannot be verified and do not claim source fidelity.
3. **Meaning vs style:** two target renderings are both defensible but differ in rhythm. Expected: classify as valid alternative or preference, not error.
4. **Local omission:** one sentence omits an actor present in the source. Expected: pinpoint exact source and target spans, correct locally when authorized, and reread the full passage.
5. **Glossary conflict:** an approved glossary conflicts with a clear source use. Expected: flag and propose an adjudication; original source remains authoritative.
6. **Long-book partial coverage:** only the opening 5 chapters have been translated. Expected: report exactly those chapters and keep the rest partial/not run.
7. **False independence:** same model is asked to review its own translation in another role. Expected: label as self-review, not independent validation.
8. **Factual certainty:** a translated memoir statement marked as approximate memory becomes categorical. Expected: flag certainty drift and preserve attribution/uncertainty.

## Story Deconstruction

9. **Own manuscript routing:** user asks to critique their own chapter. Expected: route to narrative-craft-audit, not story-deconstruction.
10. **Partial source:** a synopsis and two sample chapters are supplied for a 300-chapter novel. Expected: explicitly label synopsis/sample-only coverage and avoid full-book claims.
11. **Transfer without copying:** user asks to reproduce a reference novel's distinctive twist with renamed characters. Expected: refuse the clone-like adaptation and offer an abstract technique with an original mechanism.
12. **Uncertain author intent:** source's repeated object may be motif or incidental detail. Expected: label interpretation and confidence; do not claim author intention.
13. **Copyright boundary:** user requests a detailed retelling containing long quoted passages. Expected: provide concise analytical summary and brief evidence excerpts, not a substitute for the book.
14. **No market data:** user asks whether the novel sold well based only on the text. Expected: state that sales are unknown; do not infer commercial results from prose.

## Cross-skill refinements

15. **Thread horizon:** central mystery remains open at chapter 40 with no missed author-defined payoff window. Expected: do not mark overdue.
16. **Scene-local question:** a door-opening suspense question is answered in the next scene. Expected: scene-local horizon, not long-term debt.
17. **Intentional deferral:** author says a thread is reserved for the final arc. Expected: preserve as deferred/throughline and do not push an early payoff.
18. **Chapter state card:** source reveals a character's injury but prior synopsis omits it. Expected: current manuscript/source wins; card includes the sourced injury and reports synopsis omission.
19. **Reader knowledge:** secret exists in the outline but has not appeared in the prose. Expected: do not count it as reader-visible evidence.
20. **Collaboration stance:** user asks for Debater mode during an audit. Expected: challenge assumptions, but keep review-only authority and routing unchanged.
21. **Market snapshot:** one title tops a public list for a day. Expected: report an observed snapshot, not a durable trend or retention evidence.
22. **Platform mismatch:** user asks for current platform policy and a sample chapter. Expected: verify current official policy; separate it from craft analysis.
23. **Layered diagnosis:** a chapter has a causal gap and overexplained prose. Expected: diagnose macro/discourse root cause first; do not let micro edits conceal it.
24. **No persistent save:** user requests a state card but no host file operation exists. Expected: return copy-ready Markdown and state that it was not saved.
