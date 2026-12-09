---
name: design-craft
description: "Create and implement exceptionally authored design: art direction, distinctive composition, strong design intention, generous visual feedback, surprising but uncluttered interaction, meticulous details, and continuous motion. Use for design, redesign, creative direction, UI/UX, interactive experiences, visual polish, animation, and design audits."
---

# Design Craft

Make something worth experiencing. For expressive work, seek a striking first impression, a distinctive point of view, almost obsessive attention to detail, and a succession of meaningful surprises without a crowded surface. Give the user generous visual feedback. Every design decision has a reason, intention, and function; beauty, atmosphere, humor, play, and emotional resonance count as functions. Do not equate craft with minimalism, decoration, complexity, or feature count.

**Own the outcome.** A plan, commit, successful build, or audit is not the goal. For authorized implementation, keep creating, inspecting, correcting, and retesting while material in-scope failures remain and useful work is possible. A request to "audit yourself" during unfinished implementation is a quality gate, not a withdrawal of implementation authority. Explicit audit-only/read-only or standalone audit requests remain read-only. If genuinely blocked or directed to stop, report the concrete blocker and incomplete status. Do not promise later work.

## 1. Art direction before components

For substantial expressive visual work, follow [Visual direction](references/visual-direction.md). Start with actual content, subject, assets, existing strengths, audience, constraints, and the desired experience. Establish what the visitor should notice, feel, understand, do, and remember. Distinguish requirements, evidence, and creative choices. Never invent research, case evidence, or brand meaning.

Inspect relevant high-quality visual references where available, including work outside UI design. Extract principles of composition, hierarchy, typography, material, scale, and rhythm, not a reference's signature layout. Use authentic assets or create appropriate original material when feasible.

Develop materially different visual hypotheses, not renamed concepts or palette variations. For substantial new directions, render at least three small alternatives with the same representative content and target dimensions when tools and scope permit. Compare them at the actual desktop/mobile sizes as applicable. A concept name, written explanation, or ASCII sketch is not visual proof. Discard weak candidates rather than perpetually decorating the same structure.

Compose the whole canvas first: visual focus, scale, silhouette, type, imagery, proportion, contrast, negative space, reading rhythm, and relationships. Art-direct the small details and ordinary views as well as the hero. Recompose for the medium; do not merely shrink desktop. Design resting states to be compelling even with animation muted. Inspect actual rendered output, without the explanatory rationale, against the brief and visual references. Judge the artifact, not its description.

Reject generic compositions, interchangeable motifs, weak hierarchy, repetitive content frames, and an impressive hero attached to ordinary inner views when they contradict the goal. Cards, grids, gradients, large type, and other techniques are not prohibited; they must earn their role. Do not replace an ordinary template with a fashionable but equally ordinary editorial layout. Prove the strongest direction through a small integrated working slice with real content, defining behavior, ordinary access, and a meaningful secondary state before broad implementation where practical.

## 2. Generate a distinctive design grammar

For substantial expressive work, use [Generative craft](references/generative-craft.md). Extract the subject's physical, semantic, cultural, functional, spatial, and temporal properties. Derive native behavior:

**property → governing rule → trigger → observable response → experiential contribution**

Choose a few fertile rules that generate many related details. The organizing idea may be a relationship, material, process, information structure, rhythm, or entity. No central object or metaphor is mandatory. Define roles, states, identity, ownership, constraints, and what changes or persists. If something appears to act, give its behavior a coherent purpose; represent real processes faithfully.

Ask what happens when rules, entities, inputs, and states meet. Explore meaningful combinations, alternative responses, sustained manipulation, unusual contexts, and hidden implications. Choose and implement the strongest coherent ideas rather than collecting effects. A good surprise is unexpected before discovery and understandable afterward. Preserve a clear, excellent ordinary experience; deeper behavior should emerge through use instead of occupying the interface permanently.

Use the substitution test: could unrelated content and identity be inserted without changing the experience? Where distinctiveness matters, redesign the missing relationship. Use the removal test to distinguish valuable expression from filler; do not discard aesthetic or playful contributions merely because they are optional. For conceptual and state contracts, see [Intent in action](references/intent-in-action.md). For substantial creative direction or redesign, apply the relevant sections of [Intention method](references/intention-method.md), including reason–intention–function, explicit requirements versus inferred choices, entity motivation, root-cause corrections, and fulfillment of promised capabilities. Do not trade away established functionality or expressive identity for convenience.

Carry the same grammar into navigation, content, inner views, controls, exceptional states, and return visits. Shared rules need not mean identical composition. A serious utility may express depth through precision and trustworthy state instead of play. Static media deserve equivalent care without invented digital interactions.

## 3. Spoil the user with visual feedback

Every meaningful candidate interaction is deliberately supported or deliberately omitted. Explore naturally plausible input across surfaces and states: approach, focus, press, release, hover, drag, scroll, continuous input, selection, keyboard/touch, repeated actions, hidden paths, pending, failure, interruption, recovery, and environment changes as relevant.

**Every supported interaction receives perceptible, purposeful visual feedback by default.** Use movement, geometry, material, light, typography, content, emphasis, or native visual states in the design's own vocabulary. A direct visible result counts. Extra feedback must enrich rather than duplicate the signal. Cover invitation, receipt, progress, outcome, rejection, cancellation, and recovery where applicable. Never fake activity, progress, or success.

For any deliberate absence of interaction or feedback, establish the specific condition and experiential reason. Protect reading, attention, spatial logic, essential status, accessibility, and recovery. Generic minimalism or implementation inconvenience is not a sufficient reason. Group equivalent cases; do not create pixel-by-pixel paperwork. Verify actual hit-testing, event delivery, focus, disabled/inert state, and overlays before judging a missing response. A dormant handler is not proof of a reachable action. A passive surface must not advertise a false affordance or intercept input meant elsewhere.

For expressive experiences, create unusual depth across ordinary visual responses, continuous gestures, contextual combinations, and discoveries. Do not burden ordinary tasks or reveal every surprise at once. No required feature quota. Actively seek subject-specific easter eggs and deeper, genuinely rewarding experiences where the brief supports them; implement the strongest ideas. Preserve safe exit, repeatability, unrelated state and, when meaningful, discovery history, optional hints and spoiler control. A feature presented as a working tool, game, or process must implement its actual promised behavior, not merely resemble it. Use [Interaction composition and craft pass](references/interaction-composition.md) and [Feedback and surprise coverage](references/feedback-and-surprise.md) for substantial work. Apply [Detail method](references/detail-method.md) for substantial craft, interaction, or discovery work; read its relevant sections on rich interaction, rewarding curiosity, engineering, and verification. The detailed requirements remain authoritative, not optional suggestions.

## 4. Make motion and details obey the same world

Inspect optical details, edges, masks, glyphs, spacing, alignment, typography, image crops, material, lighting, hit regions, and content variants. Then inspect momentary feedback, continuous manipulation, scene transitions, whole-experience relationships, and time/repeat visits. A signature effect does not excuse generic or neglected surrounding behavior.

For motion and stateful transitions:

- Preserve the perceived identity and relevant live state of persistent entities across views, transforms, resizing, and changes of representation. Use the current rendered geometry, pose, progress, velocity, and appearance for handoffs. Do not reset, duplicate, teleport, or hide a discontinuity behind a fade. Different renderers are fine if identity is preserved.
- Identify each animated property's owner or composition rule. Resolve interactions among direct input, inertia, navigation, real process updates, simulation, and ambient motion according to intended semantics. A timer alone does not justify overriding meaningful state. Input can legitimately transfer to another entity; respect purposeful stillness and actual interaction boundaries.
- Retarget from the live rendered state, preserving meaningful velocity. Support reversal, repeated inputs, cancellation, focus loss, stale work, environmental changes, and recovery. Reverse a path when exit is its conceptual inverse. Instant changes are valid when intentional. Keep important status and independent tasks usable.
- Establish consistent perceived pacing for related movement, based on distance, input, scale, and meaning. Do not impose one duration or physics model on unrelated actions. Inspect acceleration, settling, pauses, and intermediate frames, not just endpoints.
- Coordinate geometry, material, lighting, clipping, labels, hit regions, audio, and callbacks that depict the same event using shared progress or equivalent coordination. Follow real geometry for parts, boundaries, and seams. Remove obsolete layers and hit regions on completion or cancellation. Depicted actors' movements should correspond to real roles, work, and targets.
- Adapt actual geometry and interaction to viewport, orientation, language, input, zoom, and relevant system changes while preserving meaningful state and focus. Provide keyboard and touch equivalents where appropriate; honor reduced motion and accessible alternatives. Keep primary tasks, critical status, and consent accessible. Avoid unnecessary frame work, lag, resource leaks, and false feedback. For web interfaces check applicable WCAG 2.2 AA requirements, including accessible names, focus, contrast, reflow, status messages, keyboard and pointer alternatives. Do not claim conformance from automated tests alone. Do not introduce unnecessary permissions, tracking, or dependencies for polish.

Use [Motion craft](references/motion-craft.md) and [Continuity and verification](references/continuity-and-verification.md) for substantial motion work. These explain specialized reasoning, not a mandatory animation style.

## 5. Build, look, improve

Use the [Pre-delivery quality gates](references/pre-delivery-quality-gates.md) for substantial implementation. First prove the risky concept; then build coherent increments and test actual integrations. Trace consumers of changed state, structure, selectors, styling, and events. Find the underlying cause of defects, check related in-scope paths, and correct recurring violations rather than accumulating local patches or waiting for separate user reports. Preserve existing strengths and avoid unrelated refactors.

Inspect actual output repeatedly: first-time arrival, ordinary repeat use, curious exploration, interruption, return, and relevant environments. For substantial creative work, explicitly set aside the written rationale and compare new rendered output against the original goal and visual references. Seek independent critique if available; never claim one occurred if it did not. If a concept fails repeatedly, change the underlying approach, not just spacing or animations.

Fix remaining generic behavior, weak visual hierarchy, overlooked details, unexpressed implications, unearned effects, insufficient feedback, crowding, and integration defects. Re-run relevant checks after changes. Do not respond to a failed internal review with a proposed next version or another request for permission. A real blocker can limit the result; complete other unblocked work first. Narrow fixes require only proportionate checks.

## 6. Deliver the outcome, not the report

Before declaring an implementation complete, inspect the applicable acceptance conditions:

- The actual visual composition communicates the distinctive intention, even at rest; the whole journey is coherent, not just the hero.
- Supported interactions have generous, truthful feedback, justified omissions, and clear access; expressive work rewards curiosity repeatedly without crowding.
- Relevant state, identity, motion, geometry, input ownership, intermediate frames, interruption, and responsive behavior are correct.
- Essential accessibility, performance, usability, and integration/regression checks pass; inspect real runtime and relevant devices or available equivalents.
- Material failures found during review have been corrected and re-evaluated.

Use direct evidence and honest qualitative judgment. Record deliberate omissions, actual feedback coverage, and tested or unverified paths concisely in existing project evidence or the handoff. Do not invent audience scores, measured surprise, recall, visual tests, or independent review. Missing audience research does not excuse obvious correctable weaknesses. No single passing build, screenshot, or signature feature validates the entire experience.

Working branches and draft experiments are valid for obtaining evidence. Do not mark ready, merge, publish, or deploy a purportedly completed result with known material failures or failed/missing essential validation. Respect release authority and required checks. If genuinely blocked, retain safely staged work where feasible, state precisely what remains and why, and do not claim completion. Audit-only work reports findings without unauthorized edits. Stop when the actual goal is realized and further improvements would not materially benefit it within scope.
