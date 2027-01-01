# Erotic intimacy and subtext craft framework

Version: 2026-11-20

## Purpose

This framework adapts a narrow but useful distinction from erotic-discourse research into a literary editing method. It helps Story Builder distinguish a neutral statement, a romantic gesture, a context-dependent suggestion, advanced flirting and clearly erotic expression. It does not classify whole manuscripts, impose a universal rating, or equate erotic content with good writing.

## Research basis and limits

Kołos, Lorenc, Wiśnios and Karlińska, “Behind Closed Words: Creating and Investigating the forePLay Annotated Dataset for Polish Erotic Discourse,” *Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics*, 2025, pp. 2416–2432, DOI: 10.18653/v1/2025.acl-long.120; preprint arXiv:2412.17533.

The authors define their erotic class to include sentences describing sexual activities and desires, advanced flirting with evident erotic undertones, references to past sexual activity and explicit fantasies. Their guidance excludes mere mentions of genital terms, publicly accepted romantic behavior such as kissing or holding hands, physiological descriptions and neutral discussion of sexuality. Their ambiguous category covers sentences whose erotic connotation depends heavily on context and which could reasonably be interpreted non-erotically in a neutral context. The annotation unit is a sentence, and the authors explicitly state that text quality/correctness was outside the task.

**Transfer boundary:** These distinctions can sharpen editorial attention, but a sentence-classification dataset is not a theory of literary craft. The paper does not establish how to write better erotic scenes, how readers universally respond, or what works in English/Bangla/Japanese/Korean prose. Story Builder therefore uses it as a prompt for contextual reading, not as a source of prescriptive rules or numerical scoring. No dataset or classifier is bundled.

## A practical craft continuum

These are flexible editorial descriptions, not fixed categories:

1. **Neutral reference:** conveys information about bodies, relationships, sex or physiology without inviting erotic interpretation.
2. **Romantic/intimate gesture:** communicates affection or closeness, such as a kiss, hand-holding or comforting touch. It may be emotionally important without being erotic.
3. **Suggestive/context-dependent subtext:** an ordinary action or phrase gains a second meaning through history, timing, attention, proximity, secrecy or the characters' awareness.
4. **Advanced flirtation / deliberate erotic invitation:** a character knowingly creates or answers erotic implication through double meaning, a deliberate pause, a chosen touch, an invitation or a boundary test.
5. **Explicit erotic expression:** directly depicts sexual desire, activity or fantasy. Use only when requested and appropriate to the characters, audience and project boundaries.

A line can shift along this continuum when its context changes. Avoid treating the continuum as a one-way escalation ladder: scenes can retreat, pause, turn awkward, become tender or return to neutral conversation.

## Why context changes a line

Evaluate six interacting variables:

- **Intent:** Is the character trying to comfort, tease, provoke, seduce, reassure, test, distract, control or avoid?
- **Attention:** What detail does the viewpoint notice, and why would this character notice it now?
- **History:** What shared memory, prior boundary, unresolved conflict or established attraction gives the action meaning?
- **Timing:** Does the gesture occur during danger, an argument, a private pause, an apology, a negotiation or ordinary routine?
- **Response:** Does the other character reciprocate, misread, freeze, deflect, refuse, negotiate or change the subject?
- **Consequence:** Does the exchange alter trust, vulnerability, leverage, expectation, shame, desire or the next decision?

No single cue, including anatomy, breath, proximity, touch or a double entendre, determines the reading by itself.

## Line-level editing questions

1. What is the literal meaning?
2. What is the intended second meaning, if any?
3. What in the surrounding scene licenses that second meaning?
4. Whose attention is controlling the description?
5. Does the line belong to this character's voice?
6. Is the ambiguity intentional and legible, or merely vague?
7. Does the line add new pressure or repeat an existing beat?
8. Does the reader have enough context to understand the invitation, refusal or misreading?
9. Is the physical action possible and spatially clear?
10. Does the line preserve the intended consent and power dynamics?

## Craft principles

### 1. Desire is specific

Attraction becomes convincing through the particular thing a character notices, remembers, chooses or risks. Generic declarations of heat can be replaced by character-specific attention, but specificity must arise from the established POV rather than decorative body inventory.

### 2. Subtext needs evidence

An ambiguous line works when readers can connect it to context. If no prior action, history, timing or response supports the implication, it may read as random or confusing. If the text explains the implication immediately after the line, it may be over-explaining.

### 3. Flirtation is an exchange

Advanced flirting usually has an initiator, a signal, a response and a changed understanding. The response need not be reciprocation: evasion, refusal, deliberate misunderstanding or a counter-move can also define the character dynamic. The narrative should make the choice legible.

### 4. Restraint can carry charge

A character may choose not to touch, may withdraw, may ask instead of assume, or may redirect the conversation. Restraint becomes meaningful when the reader understands what the character wants and why the choice matters. Repeated near-contact without changed stakes becomes a mechanical loop.

### 5. Explicitness is not intensity

More anatomical detail does not automatically produce more emotional or erotic force. A scene's intensity may come from vulnerability, mutual recognition, a difficult decision, power negotiation, trust or consequence. Match the degree of explicitness to the user's request and the work's audience.

### 6. Physical clarity matters

Track position, contact, movement, clothing and the sequence of actions. Avoid contradictory choreography, impossible reach, repeated micro-actions, or bodies treated as disembodied props. Let sensory detail follow viewpoint attention.

### 7. Consent and power must remain readable

Distinguish invitation, negotiation, reciprocal choice, refusal, pressure, coercion and incapacity. In dark romance, morally compromised behavior may be part of the intended story, but the prose should not accidentally erase a character's inability to refuse or recast coercion as mutual consent. Consensual negotiated power play is not interchangeable with sexual violence.

### 8. Intimacy changes the story state

Unless the scene is intentionally atmospheric, ask what changes afterward: trust, information, vulnerability, leverage, secrecy, expectations, regret, tenderness or conflict. Update continuity where the change affects later behavior.

## Common failure modes

- Treating every kiss, touch or anatomical reference as erotic.
- Treating neutral dialogue as seductive solely because it occurs between attractive characters.
- Making every line a double entendre until characters sound like they are performing for an audience.
- Repeating the same breath, pulse, jaw, gaze and shiver reactions across scenes.
- Using generic heat metaphors instead of character-specific perception.
- Escalating physical contact without a corresponding change in choice, trust or tension.
- Confusing possessiveness or coercion with consent.
- Explaining subtext after the dialogue has already made it clear.
- Making every intimate scene end in a kiss, confession or interruption.
- Assuming that more explicit prose is always more commercially effective.

## Scene audit worksheet

For a requested scene, record only what is useful:

- Scene purpose:
- Relationship stage and recent change:
- POV and what this character notices:
- Desired explicitness / platform rating:
- Initiation and response:
- Consent, boundaries and power:
- Key charged line/action and its contextual cue:
- Where tension rises, pauses or retreats:
- What changes by the end:
- Continuity consequence:

## Example of contextual reinterpretation

Original neutral action: “He moved the glass away from the edge.”

In an ordinary dinner scene, this is simply practical behavior. After a tense exchange in which he has been watching her hands shake, the same action may communicate care. If she has just challenged his control over the room and he moves the glass without breaking eye contact, it may read as a quiet assertion of control. It is not inherently erotic; the surrounding scene determines its force.

Original intimate action: “She caught his wrist before he could withdraw.”

This could express reassurance, urgency, fear, defiance, affection or erotic invitation. The viewpoint, preceding interaction, her grip, his response and the next choice determine which reading is supported. Do not assign an erotic label from the sentence alone.

## Editorial output

When reviewing lines, use concise labels such as neutral, romantic/intimate, suggestive/context-dependent, deliberately erotic, explicit, unintentionally ambiguous or tonally misplaced. Explain the cue and offer a revision only when it improves the requested effect. Do not score the prose numerically or claim that all readers will interpret it identically.
