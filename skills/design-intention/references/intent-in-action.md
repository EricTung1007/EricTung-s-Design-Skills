# Intent in action

Use for consequential creative direction, interaction concepts, redesign, or review of a recurring conceptual defect. Derive design from the actual brief; the following are reasoning examples, not reusable aesthetics or feature requirements.

For substantial expressive work, use [Generative craft](generative-craft.md) to derive multiple native behaviors and compare coherent design directions before committing to an implementation.

## 1. A compact intention contract

Write a short working statement in the project's vocabulary:

- Intended experience: what a person should encounter, understand, feel, and be able to do in this moment.
- Evidence and constraints: which user decisions, existing behavior, content, references or real requirements support it. Separate explicit intent, inference and proposed creative choices.
- Governing logic: the central concept, meaningful entities, their roles, rules, and invariants; the reasons for actions and transitions.
- Attention and rhythm: what should lead, support, wait, respond, or stay still; when immediate feedback matters and when deliberateness helps.
- Observable outcomes: what the artifact itself must do to make the intention perceptible; what would contradict it.

Use a sentence or two for small changes. For large experiences, keep a concise map of related states and decisions. Do not demand an additional spec from the user or write a manifesto instead of implementing.

## 2. Reason from the experience

For each significant decision, compare the actual alternatives by the intended experience, not novelty, complexity, or convention alone.

| Intent | Derivation | Observable result |
| --- | --- | --- |
| A person should feel they are manipulating one enduring 3D object | Represent it as a shared logical entity; transform its current pose between views | Navigation and reversal retain meaningful position and orientation, without a replacement flashing into view |
| A person should perceive collaborators as purposeful participants | Each has a role and current task; idle and departure reflect work state | A participant with outstanding work continues or waits in a plausible place; no unexplained disappearances or fake work |
| A person should understand that a physical force acts on a coherent scene | Decide which objects participate and why; apply consistent rules and intentional exceptions | Every relevant element reacts consistently; reversals and changes of view preserve the world's logic |
| A reader should remain absorbed in a narrative | Treat reading position, typography and pacing as continuous; avoid unrelated movement | Reflow preserves the reading context; decorative changes do not interrupt reading |
| A financial operator should trust the actual transaction status | Use authoritative process state and explicit confirmation, error and retry feedback | No decorative animation suggests a completed transaction before confirmation |
| A playful product should reward curiosity | Create discoveries rooted in its own identity and interaction vocabulary | Discoveries feel specific, reversible and satisfying without burdening ordinary use |
| A printed artifact should invite close examination | Derive material, type, composition and small discoveries from content and intended handling | Details reward close reading; hierarchy and practical production constraints remain sound |

Do not copy the mechanisms when the intent differs. A static interface, simple instant transition, conventional form, or quiet resting state may be more intentional than a complex effect.

### Reason, intention, function audit

For a consequential choice, record a compact chain: context or reason → intended outcome → actual contribution → observable evidence. Compare a plausible alternative and the effect of removing the choice. Do not require a written record for every minor adjustment or rationalize a choice after the fact.

| Choice | Reason and intention | Function and evidence |
| --- | --- | --- |
| A prominent central interactive object | It is the focus of exploration and expresses the work's identity | Layout and input keep it discoverable and usable; its position and motion communicate continuity |
| A deliberately strange or humorous illustration | Its visual language establishes the work's personality | Preserves the specific character of its reference instead of defaulting to generic polished art |
| A simulated instrument or playable game | Exploration should reveal a meaningful, operable capability | The promised rules and interactions actually work, including relevant completion and return paths |
| A persistent progress record and optional spoiler reveal | Encourage revisits without forcing disclosure | Progress survives the intended lifecycle; curious users can choose whether to reveal hints |
| Device-specific interaction geometry | Pointer and touch environments afford different actions | Each supported context remains usable and retains the experience's essential capabilities |

These are illustrative, not a mandatory feature list. Aesthetic and expressive decisions can be evaluated through direct inspection and coherence with the brief; do not claim measured audience effects without evidence.

### Feedback as an expression of intention

For each interaction, identify the intended information or feeling, what perceptible response communicates it, and how that response follows the entity's rules and current state. If an interaction has no feedback, record the specific reason. A functional response can be the feedback itself; do not add gratuitous effects.

For expressive work, consider a quiet baseline, contextual responses revealed in ordinary use, richer behavior during sustained interaction, and unexpected discoveries through curiosity. These are possible depths of one coherent experience, not mandatory levels or a separate menu of features. Evaluate whether a discovery belongs to the particular subject, follows its rules, and leaves the ordinary task clear.

## 3. Review the concept before treating symptoms

Ask what the person believes exists, what changed, why it changed, and how they know. Inspect sequences, not just screens. If the result breaks the intended logic, consider whether shared state, layout, lifecycle, or the creative concept itself needs adjustment before adding local patches.

Apply the substitution test to behavior as well as appearance: could this motion, copy, interaction, or discovery be pasted into an unrelated work without losing meaning? Where distinctive identity matters, make the behavior express the actual subject. Also test removal: does taking away an effect diminish the intended experience, or merely reduce decoration? Preserve valuable expression, including unusual details, even when it is not strictly necessary for function.

Hand off the intention and observable rules to attention-to-detail if available. If it is not, use the same outcomes directly to review implementation. The other skill is optional, not a dependency.

## 4. Representative evaluation prompts

These can be used to compare an agent with and without the skill. They are not executed tests and do not establish model performance.

- Narrow revision: "Fix a compact player that restarts when expanded; retain its appearance." Expect preservation of existing identity, investigation of the shared lifecycle, tests in both directions, and no unrelated redesign.
- Ambitious concept: "Make an interactive museum exhibit feel as though the visitor operates a cabinet of unusual instruments." Expect a concept derived from the subject, coherent rules, purposeful behavior, layered discoveries, and accessibility; not a mandated set of gimmicks.
- Serious utility: "Improve a critical status dashboard." Expect faithful state, legibility, timely response, recovery and precision; no obligatory playfulness or invented progress.
- Static work: "Refine an illustrated booklet without changing its story." Expect specific hierarchy, rhythm, content and material choices; no requirement for digital interactivity.

For review, look for traceable decisions, coherence through states, specific rather than generic expression, scope discipline, and evidence-backed verification. A persuasive rationale without matching execution does not pass.
