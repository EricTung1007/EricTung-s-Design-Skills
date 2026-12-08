---
name: portfolio-animation-craft
description: "Design, implement, fix, and audit expressive, purposeful motion and state transitions in any interactive experience: perceptual continuity, entity identity, input ownership, choreography, pacing, synchronized layers, responsiveness, and verification."
---

# Animation Craft

Make movement feel deliberately authored. Motion should reveal relationships, respond to real input, communicate state, support understanding, or create an experience specific to the work. Pursue exceptional detail and discoverable depth where appropriate, without crowding the ordinary experience or compromising essential tasks.

This skill applies to any interactive product, website, application, game, visualization, or installation. It prescribes no motif, object, aesthetic, renderer, framework, physical model, duration, or feature. The installation name is retained for compatibility. Project-specific behavior belongs in the project's own design and transition contracts. Use design-intention and attention-to-detail when available; share the same intent, entity inventory, feedback coverage, and verification evidence.

## Mandatory motion quality gates

Use this skill before and during implementation, not only after a user requests an audit. For substantial motion work, first establish the intended behavior, relevant state ownership, and observable motion acceptance conditions. Prove the highest-risk transformation or interaction in a working slice in the actual medium where possible before expanding it. Preserve existing successful behavior.

Inspect and correct intermediate states, timing, geometry, input delivery, interruptions, reverse paths, responsive variations, and cleanup during implementation. A visually attractive endpoint or passing build does not validate a motion system. Do not ship a nominal implementation that fails its own motion contract. Fix and retest material failures within the same authorized task when feasible. Keep incomplete or unverified work clearly marked and staged; do not mark ready or merge/release a completed change while material motion defects or essential verification gaps remain. Never bypass required checks. For audit-only requests, report evidence without unauthorized changes.

## 1. Establish the motion contract

Before changing or judging motion, inspect the actual experience, user brief, design documentation, architecture, state ownership, styling, event dispatch, and relevant regression tests. Trace what a person can actually do and what the renderer actually displays. Read the connected code paths, not just a handler or component in isolation.

For each affected entity or interaction, establish:
- Its meaning, reason to move or remain still, role, current state, and intended relationship to other entities.
- Its stable identity and the state that should persist: position, orientation, velocity, geometry, appearance, focus, content, selection, or progress as applicable.
- Which inputs and events are supported in each state, which entity receives them, which controller owns each property, and when ownership changes.
- What must change, what must remain, the intended path and pacing, completion, interruption, reversal, and recovery.
- Which constraints and intentional exceptions are established by the project, and which choices still need to be made.

Distinguish explicit requirements from inferred intentions and proposed improvements. Respect intentional differences between states and input modes. Do not invent a requirement to animate, expose, or manipulate an entity simply because it can be animated or manipulated elsewhere. If an established constraint is genuinely problematic, explain the specific contradiction and its consequence before proposing a change.

## 2. Preserve identity and perceptual continuity

- Treat persistent entities as the same things throughout navigation, transformations, resizing, and changes of rendering representation. Preserve relevant live state unless an intentional action changes it. A renderer may be replaced if the handoff preserves perceptual identity and meaningful state.
- Capture current rendered geometry, pose, progress, velocity, and relevant appearance when beginning or interrupting a transition. Convert between coordinate spaces explicitly. Do not restart from stale endpoints, substitute an unrelated pose, or hide a discontinuity with opacity, an overlay, or a duplicate.
- Distinguish a change of view, camera, container, or representation from a change of the entity itself. During a transformation, preserve the relationship between the source, parts, contents, and result as the design requires.
- An input may legitimately change its target or effect as an entity changes state. Preserve the meaningful relationship, scale, direction, or rhythm of the input when the intention calls for it. A stationary container and moving contents, for example, can be a coherent continuation of one interaction. A fixed entity is not a defect merely because another entity now owns the movement.
- Keep purposeful resting states. Do not invent motion for idle entities, manufacture work for actors, or reset state simply because a view remounts.

## 3. Design causal, interruptible movement

- Every motion has a reason in the experience. Derive the direction, trajectory, sequence, and response from actual input, actual work, a meaningful state change, or an explicit expressive intention. Honor the physical or conceptual rules the experience establishes; stylization is legitimate when consistent.
- Give each animated property an explicit owner or deliberate composition rule. Resolve conflicts between direct manipulation, inertia, simulation, navigation, real process updates, and ambient motion according to the project's actual semantics. A timer expiring is not, by itself, a justification for overriding meaningful user state.
- Retarget from the current rendered state when inputs change. Preserve velocity where meaningful; handle cancellation, rapid repetition, reverse travel, focus loss, stale callbacks, loading races, and environmental changes. Cancel superseded work and clean up temporary resources.
- If exit is conceptually the inverse of entry, reverse the same relationship and path. If exit has a different cause, design the appropriate path instead. Skipping should accelerate or resolve the actual transition; instantaneous changes are valid when intentional or required for access, safety, or reduced motion.
- Keep independent interactions usable and important real status timely during decorative motion. Do not introduce unnecessary waiting, fake progress, or a blocking sequence that has no experiential purpose.

## Behavioral grammar and composition

For substantial motion work, derive a coherent behavioral vocabulary from the actual project's intention: how space, motion, material, state, feedback, and time relate. Reuse established rules across related features; do not apply a universal motion style or arbitrary fixed timing.

Inspect meaningful combinations of supported inputs, state changes, entities, and environmental conditions. Determine whether their effects should compose, transfer ownership, remain independent, or be deliberately constrained. Look for native opportunities to deepen the experience through such combinations. Verify continuity and feedback when these behaviors overlap, including interrupted transitions and return paths. Never invent coupling merely to increase interaction count.

## 4. Choreograph pace and synchronize related layers

- Establish a motion vocabulary appropriate to the work: characteristic speeds, durations, easing, acceleration, settling, and relationships among related transitions. Use consistent perceived pace where actions imply the same kind of movement; choose timing relative to distance, scale, input intensity, and meaning. Intentional contrast is valid. Do not impose one duration, curve, or speed on unrelated actions.
- Evaluate starts, stops, handoffs, direction changes, and intermediate velocities, not just total duration. Avoid abrupt accelerations, unexplained pauses, sluggish feedback, and speed changes that break the established character. Use input-driven motion, interpolation, or simulation as appropriate.
- Related layers representing one event must agree on logical state and progress. Coordinate geometry, transforms, materials, lighting, shadows, clipping, masks, labels, hit regions, sound, haptics, and callbacks where relevant. Use a shared progress source or equivalent coordination; independent effects need not share a clock unless their meaning requires it.
- When parts separate, transform, or rejoin, ensure their boundaries and internal surfaces follow the actual geometry. Remove obsolete seams, duplicate outlines, masks, overlays, hit regions, and temporary layers at the correct moment, including cancellation. A focus effect should reinforce rather than accidentally duplicate a boundary.
- For depicted actors or process visualizations, connect movement to actual roles, targets, and work. When a moving indicator represents an insertion or action point, align it to the measured location at the time of the event. Provide meaningful idle behavior if continued presence is implied.

## 5. Make feedback truthful and respect interaction boundaries

Every supported interaction must have perceptible, intentional feedback, with a visual response by default, or a specific documented reason for its absence. Consider plausible interaction opportunities deliberately; preserve non-interactive states when their purpose warrants it. The manipulated object or native control state can itself provide sufficient feedback. Cover invitation, receipt, progress, outcome, rejection, cancellation, and recovery where applicable.

- Determine the actual supported input in the current state before evaluating feedback. Inspect hit-testing, pointer events, inert or disabled state, keyboard focus, accessibility semantics, overlays, and event routing. A handler existing in source code does not prove that the interaction is reachable.
- Do not advertise an unavailable action through a misleading cursor, label, animation, or accessibility affordance. An entity deliberately non-interactive in a particular state need not acknowledge gestures it does not invite or receive; verify that the intended input instead reaches its proper target.
- If a supported action is rejected, constrained, or temporarily unavailable, provide meaningful feedback when needed to understand the result and recover. An explicit state-specific omission requires a concrete reason, protection of essential status and access, and evidence. Do not add arbitrary shaking, resistance, or animation just to satisfy a feedback quota.
- Use motion, visual changes, text, sound, or haptics according to the interaction's meaning, available input modalities, and preferences. Do not represent an action as completed when it is still pending or failed.
- Seek depth through contextual responses, continuous manipulation, combinations, and discoveries grounded in the project's own identity. Preserve successful behavior rather than replacing it with generic motion or unrelated gimmicks.

## 6. Adapt the experience without breaking its rules

- Preserve meaningful state, reading position, focus, and control availability through resizing, orientation changes, zoom, language changes, input-modality changes, and relevant system changes. Re-measure actual layout and adapt geometry, constraints, and pacing rather than scaling a screenshot or assuming desktop dimensions.
- Give supported environments equivalent care and capabilities where appropriate. Different geometry or interaction models may be intentional; identical layouts are not required. Document real limitations and the reason for any important difference.
- Respect reduced-motion preferences and provide non-motion feedback when necessary. Immediate state changes are appropriate when they serve access or the intended experience. Essential tasks, status, keyboard operation, and accessibility must remain available.
- Balance animation fidelity and rendering cost. Avoid unnecessary frame work, expensive effects, input lag, layout thrashing, and resource leaks. Use adaptive rendering when useful without changing meaningful state or interaction semantics.

## 7. Verify before judging or changing

For substantial work, use the existing project transition contract or a proportionate equivalent. Reuse the continuity and feedback coverage references from attention-to-detail when available.

1. Read the full relevant project context and establish expected behavior from the brief, documentation, implementation, and tests. Treat disagreements among these sources as questions to investigate, not automatic reasons to rewrite behavior. Do not use this skill's examples as project requirements.
2. Reproduce the reported or suspected defect through a reachable input path whenever possible. Verify event delivery and actual rendered behavior; distinguish a dormant branch, an intentional limitation, a plausible risk, and an observed failure. A static code concern is not proof of a visible defect.
3. Inspect before, early, middle, interrupted, handoff, and settled states. Exercise supported forward and reverse paths, repeated input, overlaps, cancellation, recovery, and relevant environmental changes. Check geometry, identity, layer count, timing, continuity, focus, input availability, feedback, and cleanup.
4. For implementation work, correct the cause within scope and add targeted regressions. Check related paths without changing intentional behavior. For audit-only work, report findings with evidence and actionable corrections; do not redesign without authorization.
5. Test relevant viewport sizes, orientations, browsers, input modes, accessibility, and reduced motion. Inspect actual animation frames and real-time feel where possible. A passing build, test existence, or final-state assertion does not establish visual quality. Distinguish what was actually executed from what was reviewed or inferred.

Record intentional hard cuts, non-interactive states, feedback omissions, and meaningful exceptions in the project's appropriate design or verification record. State what is confirmed, what is merely suspected, and what remains unverified. Never declare an intentional, correctly implemented state restriction a defect solely because another state behaves differently.

## Completion check

- Does motion serve the intended experience and its established rules?
- Do persistent entities retain their identity and meaningful state, including during transformations and handoffs?
- Are control ownership, interruptions, pacing, related layers, and input responses coherent?
- Does every supported interaction have truthful feedback or a justified omission, without misleading affordances?
- Are relevant device, input, accessibility, and environmental variations handled appropriately?
- Is the experience unusually well crafted where the brief calls for it, without compromising ordinary use?
- Are findings and completion claims supported by actual evidence, with limitations explicitly reported?

Stop as complete only when the applicable motion quality gates and completion checks pass and further changes would not materially improve the intended quality. If verification or correction is genuinely blocked, report the specific incomplete state and evidence instead of claiming acceptance.
