---
name: portfolio-animation-craft
description: "Design, implement, fix, and audit crafted animations and state transitions in expressive portfolios and interactive experiences: persistent objects, causal motion, synchronized layers, interruption, responsive geometry, and feedback. Includes Eric's portfolio-specific animation rules."
---

# Portfolio Animation Craft

Apply this skill to motion-intensive portfolios and other expressive interactive experiences when animation, spatial continuity, or state transitions are central to the task. It complements design-intention (why the experience behaves this way) and attention-to-detail (craft and verification). Each skill remains independently usable. If the others are available, share the intention, entity inventory, transition map, and verification evidence rather than running duplicate audits.

## Transferable motion rules

- Establish the intended experience and the identity, state, and role of each entity before choosing motion. Preserve meaningful pose, progress, focus, and ownership across changes of view. A replacement renderer is acceptable only when the perceived identity and state survive the handoff.
- Every transition has a cause. Retarget from the current rendered value when interrupted; do not reset to the old start or jump to the previous target. Let user manipulation take precedence over decorative controllers.
- Reverse an entry when the exit is conceptually its inverse; otherwise derive the exit from its own cause. A skip control accelerates the sequence when appropriate without an unexplained discontinuity. Respect reduced-motion preferences and immediate access to essential functions.
- Synchronize related layers, geometry, lighting, masks, and callbacks to the same logical progress when they describe one event. Avoid stale masks, seams, overlays, duplicate borders, and contradictory intermediate frames. Clear temporary resources at handoff and completion, including cancellation.
- Depict agents and simulated actors according to their actual role and work state: move purposefully between tasks, arrive when their action starts, and rest in a coherent idle state. Measure real layout geometry rather than estimating it.
- Every supported input must have perceptible, purposeful feedback or a specific documented reason for its absence. A direct state change may be sufficient. Preserve keyboard access, independent controls, and actual status during decorative sequences. Reduced motion must retain meaningful feedback and functionality.
- Preserve reading context through layout or language changes where meaningful. Check composition, clipping, text alignment, and border integrity at supported sizes. Give portrait and landscape equivalent care without forcing identical geometry.
- Inspect real intermediate frames, interruptions, both directions, repeated actions, and viewport changes. Reproduce reported defects, fix the cause, and add relevant regression coverage. Use the existing transition matrix or a proportionate equivalent. Document intentional hard cuts and report unverified browsers, devices, and subjective motion quality. Never infer visual success from a build alone.

## Eric's portfolio-specific rules

The following rules come from the supplied portfolio-animation-craft skill and describe the established behavior of Eric's portfolio. Apply them when working on that project or on an explicitly equivalent design. Do not introduce its 8-ball, build agents, terminal, or easter eggs into unrelated projects. For this portfolio, retain these specific behaviors unless the user intentionally changes them. Accessibility requirements, reduced motion, and essential functionality take priority over decorative motion.

### Object permanence

- The 8-ball is one object. Keep its pose across pages, scenes, favicon and easter eggs. Never swap it for a copy or reset its pose without a cause the user can see.
- The ball always spins with the page scroll on one axis. To reach a target pose (for example the upright 8 in the interactive zone), change only the start angle (phase). Do not lock, snap or add a dwell zone.
- After the user drags the ball, do not override their pose.
- When a split ball closes, the seam disappears before the ball turns. A closed ball is one solid object again.
- Center text drawn on the ball (set text align and baseline). Check that it sits on the window, with no offset.

### Causal and interruptible transitions

- Every transition has a cause and can be interrupted. A second input continues from the on-screen value, not from the target.
- Exits rewind the entry (reverse the timeline). A skip button fast-forwards; it never jumps, except where immediate state changes are required for reduced motion or essential access.
- Sync related parts on one clock (for example theme colour and ball lighting both 420 ms).
- Keep the reading position when the language or layout changes.
- Hard cuts are allowed only with a written reason (for example OS rotation or reduced motion). Record them in TRANSITIONS.md.

### Cursors (build agents)

- While writing, a cursor sticks to the insertion point. Between blocks it flies and arrives when the first character appears.
- A cursor with no work goes back to its dock and rests.
- Use measured width for labels, not estimates.

### Masks and layers

- When a text layer goes away, clear its mask on the ball in the same frame, and once more when the animation ends. Also clear obsolete masks on cancellation.
- A full scene must cover the page. No header, footer or terminal shows through. Preserve deliberate terminal access through its intended layer or reveal interaction.
- Only one line per edge. A focus state brightens the existing line; it does not add a new one.
- Check that every border is complete on all sides (for example the [esc] button), at every size.

### Feedback

- Every input gives feedback: hover, drag, wrong answer (shake), keyboard focus. For reduced motion, use a non-motion equivalent where necessary.
- Reduced motion: switch instantly, but keep instruments that show real state.
- The terminal stays usable during easter eggs.

### Verification

- Test many screen sizes (phone portrait and landscape, tablet, desktop, ultra-wide, very tall).
- Each orientation must reach the same quality. Compare landscape against portrait side by side (for example the inner wall shading of the open ball).
- Reproduce the bug first, then fix. Add a regression test to the transition matrix.
- Say clearly what was not verified (WebKit, real phone, feel).

## Completion check

Verify that motion expresses the project's intention, that every affected transition preserves its specified invariants, that independent input and accessibility remain intact, and that the reported evidence includes the actual motion rather than only endpoints. For substantial work, use the transition and feedback coverage methods from attention-to-detail if installed; otherwise apply the same checks directly.
