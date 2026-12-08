# Feedback and surprise coverage

Use for substantial interaction work, expressive design, and feedback audits. The requirement is universal feedback for every supported interaction within the affected scope. Use existing project artifacts and tests; do not create unnecessary documentation or instrumentation.

Before inventorying supported actions, deliberately assess meaningful candidate interactions and passive surfaces. Keep non-interactive states when they serve a specific purpose; verify the actual input target. Visual feedback is the default for supported interactions, including direct changes in content, geometry, material, or state. For substantial expressive work, also use [Interaction composition and craft pass](interaction-composition.md).

## 1. Inventory interactions, not components

A single element may accept multiple actions with different meanings. Enumerate supported interaction families and variations: approach or focus, press and release, tap or click, double activation, keyboard shortcuts, selection, typing and editing, scrolling, drag and drop, continuous gestures, navigation, loading, submission, cancellation, rejection, retry, repeated activation, hidden commands, and changes of environment that affect the experience. Include programmatic or assistive input where supported. Inspect non-default paths, state-dependent behavior, overlapping actions, and failed attempts.

For each applicable phase, determine what the user needs to perceive: available action, input received, action in progress, completion, failure, interruption, or recovery. Do not invent a separate phase or effect when the direct result already supplies sufficient feedback.

| Interaction / phase | Intent and actual state | Perceptible response | Continuity rule | Evidence or omission reason |
| --- | --- | --- | --- | --- |
| Drag / move / release | Manipulate a persistent object | Object follows input with coherent constraints and release behavior | Preserve live pose, ownership, and meaningful momentum | Inspect continuous movement and reversal |
| Submit / pending / outcome | Acknowledge request and communicate actual result | Immediate acknowledgment; accurate progress or status; success or error | Preserve relevant input and avoid stale results | Exercise success, failure, and retry |
| Keyboard action / blocked | Explain why operation cannot proceed | Appropriate focus, visible status, or accessible explanation | Preserve current state and focus | Exercise blocked action |
| Hidden gesture / discovery | Reward deliberate exploration | Unexpected but meaningful response consistent with the work | Preserve shared entity state; safe exit | Exercise discovery, repeat, and return |
| Press and release / no extra effect | Direct action is immediately legible | Native control state and visible result | No redundant motion | Feedback present; extra animation not needed |

These are illustrative rows, not required features. Record actual pass, fail, or unverified results after inspection. Group equivalent interactions only when they share the same feedback and state logic; do not hide exceptions inside a category.

## 2. Deliberate silence is an exception, not the default

A response already communicated by native behavior or an immediate visible result is feedback. Do not log it as an omission merely because it has no custom animation.

For each interaction or relevant phase that truly has no perceptible response, state:
- The exact interaction and condition.
- What feedback is omitted and the concrete experiential reason.
- Why that omission serves the intended function better than an available response.
- How critical status, accessibility, continuity, and understandable recovery are protected.
- Evidence of the observed behavior, or that it is unverified.

For example, revealing whether a secret sequence is partially correct may undermine a deliberate puzzle; the design may omit that specific signal while retaining ordinary input feedback and an understandable exit. A secret is not a blanket excuse for unresponsive controls. Do not omit essential transactional, safety, accessibility, or error feedback. Report remaining intentional omissions in the handoff or delivery summary. Unexplained silence is a defect.

## 3. Surprise density without surface clutter

Explore how the existing experience can support more depth than is apparent at first glance:

- Everyday response: each ordinary action feels deliberately acknowledged; avoid forcing attention onto routine operations.
- Contextual response: the same object can respond differently to relevant input direction, duration, velocity, state, surrounding entities, or prior events when that difference has a purpose.
- Sustained exploration: let a curious person discover meaningful behavior beyond a standard click or hover, using the natural interaction vocabulary of the artifact.
- Deeper discovery: where the brief supports it, connect surprises into coherent miniature experiences, combinations, or persistent consequences. Preserve identity, state, and safe return.

These are design opportunities, not a mandatory tier system. Seek exceptionally rich behavior where expression is intended; do not add a new menu, control, animation, or secret merely to meet a count. A single well-crafted object can support many discoveries. Make surprises understandable in retrospect through the same rules that govern ordinary behavior.

When several responses coexist, prioritize essential information and the active manipulation. Coordinate related reactions, subordinate or defer nonessential effects when justified, and avoid competing motion, unnecessary notices, and forced waits. Do not let repeated use become irritating. A quiet surface can contain enormous depth.

## 4. Acceptance checks

- Exercise each inventoried interaction family and relevant variations in the affected scope. Verify perceptibility, timeliness, actual state, input modality, and continuity at the point of use. Check early, middle, final, interrupted, repeated, and rejected states where relevant.
- Check accessibility and reduced-motion alternatives. Do not equate feedback with animation, color, sound, or haptics alone. Preserve essential communication when optional effects are reduced.
- Inspect ordinary task flows without exploring secrets, then inspect exploratory paths. Check whether meaningful discoveries are available without permanent visual crowding or degraded primary tasks.
- Verify simultaneous responses, rapid switching, cancellation, and return. No duplicate entities, false success, contradictory status, unexplained silence, or effect that breaks an established rule.
- Review each omission explicitly. A coverage gap is not a deliberate design decision. Document what was tested, which omissions are justified, and which checks remain unverified.

Do not declare the affected interaction system complete from a build, a few successful clicks, or final-state screenshots alone. This guide applies to functional as well as playful experiences; the form and intensity of the response depend on the intention.
