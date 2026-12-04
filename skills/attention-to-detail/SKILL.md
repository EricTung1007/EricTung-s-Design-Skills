---
name: attention-to-detail
description: "Pursue exceptional, unusually dense craftsmanship and richly interactive experiences through responsive behavior, layered microinteractions, precise visual and behavioral details, meaningful edge cases, and discoverable depth. Use when creating or refining experiences that should reward attention, feel alive, exhibit meticulous craft, or contain easter eggs, hidden interactions, or expressive polish."
---

# Attention to Detail

Aim for an exceptional, almost obsessive level of craftsmanship. Make the experience feel alive, responsive, and deliberately constructed at every scale, from immediately visible behavior to details only a curious person might discover. Seek the kind of detail that makes people wonder how someone thought to implement it.

For interactive media, actively seek rich, responsive interaction and layered depth. Do not settle for a static interface with attractive styling, a handful of standard hover effects, or the minimum behavior necessary to pass a functional test. For static or physical media, pursue the equivalent depth through the properties of that medium.

High craftsmanship does not require high interface density. A simple-looking surface can contain extensive, coherent behavior. Do not confuse restraint in presentation with restraint in craft, or proportionality with minimalism. When the brief supports an expressive experience, pursue ambitious refinements rather than defaulting to the safest, simplest result.

## Boundaries

- Start from the user's brief and the experiential intention. Infer it from actual evidence or use design-intention if available. Details must extend the character of this particular work; do not copy another project's effects or impose a universal aesthetic.
- Treat ambitious detail and rich interactivity as positive goals for in-scope expressive work. Do not use complexity, restraint, or optionality as blanket reasons to reject a worthwhile idea. Judge its actual experiential benefit and cost. Do not turn a narrowly scoped fix into an unrelated feature expansion.
- Keep essential functions legible, dependable, accessible, and safe. Preserve primary tasks, consent, critical status, and understandable errors. Do not introduce unnecessary data collection, permissions, or unrelated dependencies for polish.
- Respect serious, safety-critical, regulated, or time-critical contexts. Richness there can mean exceptional precision, clarity, responsive feedback, and recovery rather than playful distraction. Use the medium's strengths; do not invent motion for a static artifact.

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

A quiet or motionless moment can be part of a richly interactive experience. Vary intensity with the intended character and context. Do not mistake uniform motion or constant stimulation for depth.

### 4. Reward curiosity with discoverable depth

For expressive interactive work, actively consider what happens when a person explores beyond the expected path. Seek opportunities for thoughtful surprises, hidden interactions, small contextual responses, and deeper discoveries. When the brief supports them, implement the strongest ideas rather than merely listing them as optional suggestions. Easter eggs are particularly valuable when they contribute to the work's identity; they are not required in every product or every narrow task.

Treat these details as crafted experiences in their own right:
- Derive them from the subject, identity, history, content, capabilities, or audience of the work. A discovery should feel like it belongs here and could not simply be transplanted anywhere.
- Integrate discoveries into natural exploratory actions and existing surfaces. Consider subtle clues, unusual but plausible interactions, multiple discovery paths, and escalating layers of depth. Do not expose every secret through labels or permanent controls.
- Make discoveries genuinely rewarding: meaningful content, surprising behavior, humor, insight, aesthetic pleasure, or a sustained miniature experience. Where useful, let discoveries relate to one another or reveal further depth. Do not settle for a generic confetti effect or a token hidden message when the concept supports something more memorable.
- Make secrets dependable, reversible, bounded, and safe. Consider repeated activation, interruption, return visits, and exit or recovery. Preserve unrelated user state and do not conceal essential functionality.
- Provide equivalent accessible interactions where appropriate. Honor reduced-motion and other relevant preferences. Do not require extra permissions or defeat accessibility settings to access a discovery.

A person who discovers nothing must still receive an excellent experience. A curious person should be able to find additional layers of care without the ordinary interface becoming busier. Where a playful discovery would conflict with the intended experience, apply the same ambition to precision, usability, and contextual behavior instead.

### 5. Execute with ambition and engineering discipline

Inspect architecture, dependencies, existing behavior, and conventions before editing. Choose implementations that deliver the intended quality reliably. Reuse native capabilities and existing patterns when they meet the desired standard; introduce more sophisticated techniques when a concrete experiential benefit justifies them. Prefer the simplest implementation that achieves exceptional craft, not the smallest implementation that technically works.

Do not avoid a valuable in-scope detail merely because it exceeds a routine polish pass. Equally, do not introduce unrelated refactors, speculative abstractions, or costly dependencies without a concrete benefit. Keep the main experience fast and reliable; defer or isolate expensive optional behavior where useful.

For an implementation request, build the refinements rather than only proposing them. For design or critique work, deliver the requested artifact or concrete, prioritized findings without inventing an implementation mandate.

### 6. Verify at the point of use

Test the actual experience through relevant runtime checks, direct inspection, representative examples, interaction tests, screenshots, or rendering checks. Inspect the details at the scale and in the context in which they are experienced. Match verification depth to the complexity and risk of the work.

As applicable, check:
- Primary tasks remain clear and dependable; the richer behavior reinforces the intention rather than diluting it.
- Inputs and states produce the intended responses, including boundaries, rapid or repeated actions, interruption, reversal, and recovery.
- Layout, typography, content, and behavior remain coherent across relevant devices, viewports, content variations, and input methods.
- Accessibility, reduced-motion behavior, performance, responsiveness, and exit paths remain appropriate. For web interfaces, check applicable WCAG 2.2 AA requirements, including keyboard access, focus, contrast, reflow, accessible names, status messages, and pointer alternatives. Do not claim conformance from automated checks alone.
- Discoveries trigger as intended, reward exploration, and restore normal behavior without losing unrelated state. Ordinary users do not pay unnecessary cognitive or performance costs for unused features.
- Small details actually feel coherent in combination. Inspect the experience in motion when relevant, not just its individual frames or screenshots.

Do not claim runtime functionality, compatibility, physical accuracy, or experiential quality from compilation alone. Use focused regression checks for changes likely to break again. If direct verification is unavailable, identify the gap instead of declaring success.

## Stop condition

Before finishing a substantial craft pass, revisit the result with the original intention in mind. Look specifically for remaining generic behavior, neglected states, shallow interactions, and opportunities for meaningful discoveries. Ask whether the experience genuinely rewards attention at multiple scales or merely looks polished. Implement worthwhile in-scope refinements when practical; do not stop at the first acceptable solution.

Stop when the intended level of craft is achieved, meaningful defects are resolved, and further work would have little experiential benefit relative to its cost or exceed the brief. No fixed feature count is required; judge the richness, coherence, and quality of the actual result. Deliver the result, material changes, and actual verification outcomes. Keep internal review notes out of the artifact unless they serve a real purpose.

When both skills apply, reuse the experiential intention from design-intention and share verification findings. Do not repeat an audit or reopen settled design decisions without a concrete reason.
