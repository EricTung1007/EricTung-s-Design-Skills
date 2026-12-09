# Attention to Detail

This is the detailed method of the unified design-craft skill. Apply relevant sections as directed by the core; it is not a second skill or an additional review ritual. The core's outcome ownership and explicit read-only scope rules apply throughout. Preserve the original requirements; use existing evidence and avoid repeating checks already performed.

Aim for an exceptional, almost obsessive level of craftsmanship. Make the experience feel alive, responsive, and deliberately constructed at every scale, from immediately visible behavior to details only a curious person might discover. Seek the kind of detail that makes people wonder how someone thought to implement it.

For interactive media, actively seek rich, responsive interaction and layered depth. Do not settle for a static interface with attractive styling, a handful of standard hover effects, or the minimum behavior necessary to pass a functional test. For static or physical media, pursue the equivalent depth through the properties of that medium.

High craftsmanship does not require high interface density. A simple-looking surface can contain extensive, coherent behavior. Do not confuse restraint in presentation with restraint in craft, or proportionality with minimalism. When the brief supports an expressive experience, pursue ambitious refinements rather than defaulting to the safest, simplest result.

## Boundaries

- Start from the user's brief and the experiential intention. Infer it from actual evidence; use [Intention method](intention-method.md) when a detailed intention pass is needed. Details must extend the character of this particular work; do not copy another project's effects or impose a universal aesthetic.
- Treat ambitious detail and rich interactivity as positive goals for in-scope expressive work. Do not use complexity, restraint, or optionality as blanket reasons to reject a worthwhile idea. Judge its actual experiential benefit and cost. Do not turn a narrowly scoped fix into an unrelated feature expansion.
- Keep essential functions legible, dependable, accessible, and safe. Preserve primary tasks, consent, critical status, and understandable errors. Do not introduce unnecessary data collection, permissions, or unrelated dependencies for polish.
- Respect serious, safety-critical, regulated, or time-critical contexts. Richness there can mean exceptional precision, clarity, responsive feedback, and recovery rather than playful distraction. Use the medium's strengths; do not invent motion for a static artifact.

## Deliberate interaction and visual feedback (mandatory)

Treat the interaction potential of the entire affected experience as a design responsibility, including seemingly passive surfaces, content, boundaries, ordinary controls, secondary states, and environmental changes. Investigate what a person could naturally try and whether a meaningful response would deepen the experience. Do not assume that a surface must be interactive just because it is visible.

- Every meaningful candidate interaction must either have an intentional behavior or a deliberate, context-specific reason to remain non-interactive. A passive background, reading surface, disabled control, or resting actor can be correct when it protects attention, legibility, safety, spatial logic, or the intended division of control. Group equivalent decisions by a shared rule; do not create an exhaustive pixel-by-pixel inventory.
- For every supported interaction, **give the user perceptible, purposeful visual feedback by default**. Reward input generously and precisely: use direct movement, changes of material, typography, light, geometry, content, status, or other responses belonging to the design. Visual feedback can be quiet and local; richness does not require spectacle or extra visible controls.
- A native or direct visual result counts. Additional effects should improve the experience, not duplicate the signal. If visual feedback is intentionally absent, record the specific reason and provide appropriate alternative feedback where required. Maintain accessibility and honor reduced motion; sound or haptics can complement visual responses.
- Do not invent misleading affordances or force an interaction onto an intentionally passive element. Verify the actual event target and applicable state before judging a missing response. Input redirected to another entity can be a deliberate, coherent design.

## Universal interaction feedback (mandatory)

**Every interaction must have perceptible, intentional feedback.** Treat any interaction without feedback as a defect unless its omission has a specific, explicitly stated reason. This is a coverage requirement for every supported interaction in the affected scope, not a suggestion to add a few microinteractions.

- Inventory actual interactions, including ordinary, secondary, hidden, continuous, repeated, unsuccessful, and interrupted actions. Cover each applicable phase: invitation or affordance, receipt of input, in-progress manipulation or work, outcome, cancellation, rejection, and recovery. Include pointer, touch, keyboard, assistive input, and relevant environmental changes. Do not add imaginary interactions just to satisfy the inventory.
- Feedback must tell the person what happened, what is happening, or why nothing changed. A meaningful native response or direct change of the manipulated object can be sufficient; no redundant animation, sound, toast, or label is required. Distinguish prompt acknowledgment from actual completion. Never misrepresent real state.
- If an interaction or relevant phase deliberately has no perceptible feedback, explicitly record the interaction, omitted feedback, concrete reason, and why the omission better serves the intention. Examples may include a justified privacy requirement, preserving a deliberate mystery, or avoiding interference with a higher-priority signal. "Minimalism," "not necessary," implementation inconvenience, and blanket exemptions are insufficient without context-specific reasoning. Missing essential status, accessible feedback, or critical error communication cannot be excused as style.
- Derive the response from the interaction's meaning, actual input, current state, and the experience's established rules. Preserve identity, geometry, and causal continuity. Feedback may be immediate, continuous, deferred for a real reason, or quietly expressed; never insert arbitrary delays, jump cuts, unrelated effects, or generic celebration to meet a quota.
- For substantial interaction work, use the [feedback and surprise coverage guide](feedback-and-surprise.md). For a narrow fix, audit the affected interaction family and related paths. State deliberate omissions in the delivery summary or a concise project-appropriate verification record; do not clutter the interface with design rationales.

## Non-negotiable craft rules

Apply these wherever the intended experience implies them. They are acceptance criteria, not optional polish.

- Treat the experience as one continuing world, not a collection of screenshots. A persistent object is the same object throughout navigation, transformations, resize, and interaction. Preserve its meaningful state, including position, orientation, velocity, appearance, ownership, progress, or selection, unless an intentional action changes it.
- Design every visible change as a consequence of an action or event. Ask what changed, why, what remains, and what the person should perceive. Where a real object, character, tool, or process is depicted, honor its established behavior even in secondary states. Motion, sound, and feedback must communicate the same event.
- Do not hide a broken handoff behind a fade, teleport, replacement, reset, delayed callback, or overlay. These techniques are valid when they express the intended event, not when they disguise a discontinuity. Judge the perceived result; the same logical object can use different renderers if the handoff preserves its relevant state.
- A design is not complete because its endpoints work. For an interactive change, inspect the paths between states, including during interruption, reverse travel, and environmental change. A defect on a secondary path is still a defect.
- Make every refinement earn its place through a reason, intended experience, and observable contribution. Functional, expressive, aesthetic, narrative, and playful contributions are valid. Do not equate quality with feature count, decoration, or minimalism.
- Be proactive: inspect adjacent behavior for the same root problem and fix in-scope instances. Do not require the user to report each direction, viewport, or interruption separately. Protect unrelated behavior and the established character of the work.

## Mandatory implementation and delivery gates

Use this skill during implementation as well as before delivery. For substantial expressive work, follow [Pre-delivery quality gates](pre-delivery-quality-gates.md). The agent owns the creative, engineering, review, correction, and verification loop within the authorized scope. A later request to self-audit must not be required to discover or correct material failures that could have been found before delivery.

- Before broad changes, prove the distinctive behavior in a working slice where practical; inspect it in the actual medium. Establish acceptance conditions, preserve existing good behavior, and trace affected dependencies and tests.
- During implementation, review each coherent increment against the intention, interaction coverage, and relevant integration contracts. Run appropriate targeted tests; check related states, not just the newly edited component. Catch runtime errors and structural assumptions before building more on top of them.
- Before delivery, inspect the whole affected experience, including actual first encounter, ordinary and exploratory journeys, relevant viewport/input variants, intermediate frames, interruption and return. Confirm purposeful visual feedback for supported actions and reasons for deliberately passive states. Reject known material failures in intention, depth, continuity, or usability.
- If a gate fails, fix the cause, re-run affected checks, and re-inspect within the same authorized task while useful work remains possible. Do not knowingly deliver a failed review as a completed design, lower the creative standard to achieve a pass, or replace meaningful interaction with silence merely because it is easier to implement.
- Draft work and working-branch commits may be used to obtain review or CI evidence. Do not mark a change ready, merge, publish, or deploy a supposedly completed design with known material defects, failed required/relevant checks, pending required validation, or missing essential runtime/visual evidence. Respect explicit release authority and branch protection. If essential verification cannot be obtained, keep changes safely staged where possible and report the actual blocker and incomplete status. Do not invent evidence or claim a pass from an unrelated successful build or deployment.

Adapt the gates to scope and available evidence; do not add ceremonial documentation, unnecessary infrastructure, or unrelated feature work. An internal self-audit during unfinished authorized implementation is a correction gate. For explicit audit-only or standalone audit requests, report findings without unauthorized fixes.

## Method

### 1. Inspect the experience at multiple scales

Inspect the artifact, its implementation where relevant, representative content, and the actual user flow. Experience it as an ordinary user and as an unusually curious or demanding user. Do not infer behavior from screenshots or code alone when direct evidence is available.

Examine the whole journey: first encounter, comprehension, exploration, interaction, transitions, feedback, completion, recovery, and return. Look at the smallest relevant moments: approaching a control, pressing and releasing it, changing one's mind, repeating an action, interacting during a transition, encountering an empty or exceptional state, and rediscovering the artifact later. Inspect variations in content, input, language, viewport, device, environment, and user ability as applicable.

For static artifacts, inspect composition at different viewing distances, hierarchy, typography, alignment, spacing, reading order, unusual content, material, and production constraints. Look for both visible precision and details revealed by close reading or handling.

Identify functional defects, missed opportunities for responsiveness, unexpressive default behavior, subtle inconsistencies, and places where an ordinary solution could become remarkable. Fix defects that threaten primary tasks first, without treating functional correctness as the end of the craft pass.

### 2. Explore rich interaction and layered detail deliberately

Generate a range of relevant refinements before settling on an implementation. Consider modest improvements alongside ambitious ones. Ask what a particularly attentive designer or engineer would notice, what a curious person might try, and what the medium makes possible that an ordinary implementation would overlook.

Explore these layers where applicable:
- Surface precision: optical alignment, typography, spacing, visual continuity, iconography, texture, copy, and treatment of unusual content.
- Immediate response: hover, focus, press, release, selection, dragging, scrolling, keyboard and touch behavior, with responses that feel precise and connected to the action.
- Continuous interaction: map relevant input properties such as position, direction, velocity, distance, or timing to coherent visual or behavioral responses when supported. Consider constraints, momentum, resistance, elasticity, or other dynamics when they express the intended experience.
- Stateful depth: meaningful transitions, dependencies between elements, contextual changes, progress, interruption, reversal, repeated actions, and recovery. Give less common states the same care as the default state.
- Environmental and contextual response: relevant changes in viewport, input modality, content, preferences, or system state that make the experience adapt intelligently.
- Discoverable depth: unexpected but coherent responses, secondary behaviors, hidden details, and rewards for deliberate exploration.

These are avenues to investigate, not a mandatory component list. Invent details specific to the work rather than mechanically applying examples. For each promising idea, identify its experiential contribution, trigger or context, observable result, and cost. Favor combinations that reinforce each other and create depth within existing surfaces. Where scope and resources permit, pursue high-value ideas even when they require substantial implementation effort. Avoid arbitrary decoration or extra controls that add no meaningful experience.

### 3. Make interactions feel alive and trustworthy

Connect behavior to real inputs and actual states when useful. Make responses precise enough that a person can understand the relationship between their action and the result. Do not merely trigger the same generic animation for different inputs if a more expressive response would improve the experience.

- Where a real process is represented, derive feedback from its state. Never fabricate progress or activity to create a sense of responsiveness.
- Where physical behavior is implied, use geometry, timing, constraints, or dynamics that are sufficiently consistent for the intended effect. Explore more sophisticated behavior when it would materially improve the feel; do not claim fidelity beyond what is tested.
- Choreograph transitions and related elements as a coherent sequence. Preserve continuity where helpful. Handle interruption, cancellation, rapid or repeated input, loss of focus, layout changes, and recovery without jumps, stale state, or broken behavior.
- Treat sound, haptics, motion, lighting, and visual effects as expressive channels where appropriate and supported. Use them deliberately; honor relevant preferences and avoid unsolicited disruptive effects.
- Provide appropriate feedback for touch and keyboard as well as pointer input. Do not make basic understanding depend on hover, color, sound, or animation alone.

When a feature presents itself as a working game, tool, or process, implement the relevant rules, interactions, feedback, and completion/recovery conditions within its intended scope. Do not settle for a visually convincing but functionally hollow mock-up when a working implementation is requested. Verify the underlying behavior as well as its presentation. Adapt input and geometry to each supported device without unnecessarily degrading another device's established experience.

A quiet or motionless moment can be part of a richly interactive experience. Vary intensity with the intended character and context. Do not mistake uniform motion or constant stimulation for depth.

### 4. Engineer continuity, causality, and responsiveness

For substantial interactive work or a continuity defect, read [Continuity and verification](continuity-and-verification.md) and apply its relevant procedures.

**Object identity and handoff.** Identify persistent entities and their invariants before changing their behavior. Inspect state ownership, component lifecycle, coordinate spaces, layout, animations, and asynchronous work. Prefer one authoritative logical state with explicit handoffs between representations. When a new renderer takes over, initialize it from the current object, not a default pose or endpoint. Capture live geometry and progress when a transition starts or is interrupted. Keep the object visible and singular when the experience calls for it. If it splits, morphs, or leaves, the transformation must originate from that object.

**Behavior and motivation.** For anthropomorphic or process-like elements, define their role, current job, target, reason to move, and behavior while waiting. A worker with unfinished work should not vanish because one subtask ends. When idle, retain a meaningful resting state if its continued presence is implied. Enter, leave, pause, resume, and transfer work for reasons consistent with that role. Do not imply actual work where none is happening.

**Transition contract.** Identify the supported stable and transitional states, valid events, and affected entities. Define for each reachable directed transition what stays invariant, what moves or changes, the trigger and sequence, completion, and interruption/reversal behavior. Include independent interactions that can overlap. Coordinate transitions with each other; keep decorative work from blocking urgent feedback or independent input. Avoid arbitrary waits, orphaned timers, stale callbacks, and conflicting animations. Retarget from the current rendered state when the user changes their mind. Honor reduced motion without breaking identity or function. Do not add nonexistent transitions merely to fill a matrix.

**Environment changes.** Treat scrolling, viewport resizing, orientation changes, virtual keyboards, focus changes, input modality, and layout changes as events while the experience is running. Preserve spatial anchors and state according to the intention. Keep active controls visible and operable without unexpectedly shifting unrelated objects. Inspect the actual viewport and coordinate systems; do not assume desktop geometry or that a responsive screenshot proves interactive behavior.

**Depth in motion.** Inspect approaches, contact, release, rest, and aftermath, not just the central effect. Consider the material, geometry, timing, direction, velocity, constraints, and reaction of related elements when they matter. Keep all relevant representations consistent with the implied rules. Favor immediate acknowledgment and purposeful motion; deliberate delays are justified only by the experience or real work. A convincing stylized effect need not simulate everything.

### Interaction composition and multi-scale craft

For substantial expressive work, use [Interaction composition and craft pass](interaction-composition.md). Generate possibilities by combining existing entities, actions, states, and environmental rules. Ask what should respond, what should remain independent, and how feedback should be coordinated. Implement strong, coherent combinations within scope rather than merely listing them. Never couple unrelated features by default.

Inspect optical/material details, momentary feedback, continuous manipulation, scene transitions, whole-experience relationships, and repeat visits where relevant. A spectacular signature feature does not excuse generic surrounding behavior. Seek high density of meaningful responses per existing surface, not high density of simultaneously visible elements.

### 5. Create surprising depth without crowding the experience

Aim for an exceptional density of discoveries and expressive responses within the intended scope. Make people repeatedly encounter details they did not expect a designer to have considered. Do not confuse a calm first impression with shallow behavior. For expressive work, actively search for substantially more meaningful possibilities than the obvious interaction set; implement the strongest coherent ideas, including ambitious ones when justified. A conventional hover effect alone is not evidence of this depth.

Layer responses in time and context rather than displaying them all at once. Keep everyday interactions dependable and clear; reveal additional character through how an existing surface responds to input, meaningful combinations, uncommon states, deliberate exploration, repeated visits, and interactions between related entities. A surprising response should feel unexpected before discovery and understandable afterward. It must follow the intention, causal rules, persistent identity, and state continuity of the work.

Give each moment an attentional priority. Let essential feedback remain immediate and legible; coordinate secondary effects so they do not compete, delay, or obscure it. Prefer integrated, context-sensitive responses over permanent extra controls, notification piles, or unrelated effects. Do not rely on random variation, forced novelty, perpetual motion, or feature count as a substitute for imagination. Avoid turning ordinary repetition into a burden. Provide appropriate reduced-motion and accessibility equivalents without suppressing essential feedback or the meaningful discovery itself.

### 6. Reward curiosity with discoverable depth

For expressive interactive work, actively consider what happens when a person explores beyond the expected path. Seek opportunities for thoughtful surprises, hidden interactions, small contextual responses, and deeper discoveries. When the brief supports them, implement the strongest ideas rather than merely listing them as optional suggestions. Easter eggs are particularly valuable when they contribute to the work's identity; they are not required in every product or every narrow task.

Treat these details as crafted experiences in their own right:
- Derive them from the subject, identity, history, content, capabilities, or audience of the work. A discovery should feel like it belongs here and could not simply be transplanted anywhere.
- Where the intended discovery structure spans sessions, preserve appropriate unlocked state, progress, or memory without unnecessary tracking. Where an index or help surface reveals discoveries, distinguish useful guidance from spoilers and let the user choose whether to reveal surprises. Do not invent persistence or spoiler mechanisms when they do not serve the work.
- Integrate discoveries into natural exploratory actions and existing surfaces. Consider subtle clues, unusual but plausible interactions, multiple discovery paths, and escalating layers of depth. Do not expose every secret through labels or permanent controls.
- Make discoveries genuinely rewarding: meaningful content, surprising behavior, humor, insight, aesthetic pleasure, or a sustained miniature experience. Where useful, let discoveries relate to one another or reveal further depth. Do not settle for a generic confetti effect or a token hidden message when the concept supports something more memorable.
- Make secrets dependable, reversible, bounded, and safe. Consider repeated activation, interruption, return visits, and exit or recovery. Preserve unrelated user state and do not conceal essential functionality.
- Provide equivalent accessible interactions where appropriate. Honor reduced-motion and other relevant preferences. Do not require extra permissions or defeat accessibility settings to access a discovery.

A person who discovers nothing must still receive an excellent experience. A curious person should be able to find additional layers of care without the ordinary interface becoming busier. Where a playful discovery would conflict with the intended experience, apply the same ambition to precision, usability, and contextual behavior instead.

### 7. Execute with ambition and engineering discipline

Inspect architecture, dependencies, existing behavior, and conventions before editing. Choose implementations that deliver the intended quality reliably. Reuse native capabilities and existing patterns when they meet the desired standard; introduce more sophisticated techniques when a concrete experiential benefit justifies them. Prefer the simplest implementation that achieves exceptional craft, not the smallest implementation that technically works.

Do not avoid a valuable in-scope detail merely because it exceeds a routine polish pass. Equally, do not introduce unrelated refactors, speculative abstractions, or costly dependencies without a concrete benefit. Keep the main experience fast and reliable; defer or isolate expensive optional behavior where useful.

For an implementation request, build the refinements rather than only proposing them. For design or critique work, deliver the requested artifact or concrete, prioritized findings without inventing an implementation mandate.

### 8. Verify at the point of use

Test the actual experience through relevant runtime checks, direct inspection, representative examples, interaction tests, screenshots, or rendering checks. Inspect the details at the scale and in the context in which they are experienced. Match verification depth to the complexity and risk of the work.

As applicable, check:
- Every supported interaction in scope has perceptible, meaningful feedback in each applicable phase, or an explicitly stated, context-specific omission. Test failed, repeated, interrupted, continuous, and hidden interactions alongside normal ones. Check that feedback is accessible, truthful, timely, and does not break continuity. Record actual coverage and omissions; no silent gaps.
- Expressive work offers surprising depth through coherent, context-sensitive responses and discoveries. Inspect ordinary use for competing effects, repeated friction, clutter, and lost hierarchy. Inspect exploratory use for missed opportunities and shallow or arbitrary responses.
- Primary tasks remain clear and dependable; the richer behavior reinforces the intention rather than diluting it. Features fulfill the actual scope their design promises, rather than only looking complete.
- Each added detail has a discernible contribution, matches the established design language, and has not introduced unnecessary friction or weakened another supported context.
- Inputs and states produce the intended responses, including boundaries, rapid or repeated actions, interruption, reversal, and recovery.
- Layout, typography, content, and behavior remain coherent across relevant devices, viewports, content variations, and input methods.
- Accessibility, reduced-motion behavior, performance, responsiveness, and exit paths remain appropriate. For web interfaces, check applicable WCAG 2.2 AA requirements, including keyboard access, focus, contrast, reflow, accessible names, status messages, and pointer alternatives. Do not claim conformance from automated checks alone.
- Discoveries trigger as intended, reward exploration, and restore normal behavior without losing unrelated state. Ordinary users do not pay unnecessary cognitive or performance costs for unused features.
- Small details actually feel coherent in combination. Inspect the experience in motion when relevant, not just its individual frames or screenshots.

For meaningful stateful changes, enumerate reachable directed transitions of the affected subsystem and exercise each supported direction, including non-default entry points, overlaps, interruption and recovery. Check actual intermediate frames and timing, not only final screenshots or eventual assertions. Use focused automated checks for identity, geometry, progress, input and cleanup invariants where feasible, plus visual/runtime inspection for perceptual behavior. Record which paths and environments were actually tested and any omitted paths with reasons. Reproduce a reported defect before fixing it when possible, then verify the exact reproduction and its relevant siblings. Do not report a whole transition system as verified when only a subset was exercised.

Do not claim runtime functionality, compatibility, physical accuracy, or experiential quality from compilation alone. Use focused regression checks for changes likely to break again. If direct verification is unavailable, identify the gap instead of declaring success.

### 9. Iterate beyond the first acceptable result

For substantial expressive implementation, execute a creative pass and a craft pass. After the core concept works, experience the actual result as a first-time visitor, ordinary repeat user, and curious explorer where applicable. Identify remaining generic behavior, missed interaction opportunities, weak visual feedback, unearned effects, neglected details, and crowding. Implement the strongest worthwhile refinements and inspect again. Continue while concrete in-scope improvements materially deepen the experience; do not prescribe a fixed feature count or endless iteration. A narrow fix requires only proportionate related checks.

## Stop condition

Before finishing a substantial craft pass, revisit the result with the original intention in mind. Look specifically for remaining generic behavior, neglected states, shallow interactions, and opportunities for meaningful discoveries. Ask whether the experience genuinely rewards attention at multiple scales or merely looks polished. Implement worthwhile in-scope refinements when practical; do not stop at the first acceptable solution.

Stop as complete only when the applicable design, interaction, integration, and verification gates pass, meaningful defects are resolved, and further work would have little experiential benefit relative to its cost or exceed the brief. If a real blocker prevents completion, stop with an explicit incomplete status rather than transferring avoidable corrective work to the user. No fixed feature count is required; judge the richness, coherence, and quality of the actual result. Universal interaction feedback is a completion gate: do not declare the affected experience complete while any supported interaction lacks feedback without a stated, defensible reason. Deliver the result, material changes, and actual verification outcomes. Keep internal review notes out of the artifact unless they serve a real purpose.

Reuse the experiential intention and share verification findings throughout the unified design-craft workflow. Do not repeat an audit or reopen settled design decisions without a concrete reason.

For motion-intensive experiences or animation defects, use [Motion craft](motion-craft.md) for perceptual continuity, motion ownership, choreography, and layer synchronization. Reuse the same transition map and verification evidence; derive behavior from the actual project's intent and supported interaction paths.
