# Interaction composition and craft pass

Use for substantial expressive implementation, redesign, and craft audits. The objective is high experiential depth, not high feature count or permanent visual activity.

## 1. Generate meaningful combinations

Inventory the actual entities, supported actions, states, environment, and governing rules. Examine meaningful combinations, not the mathematical Cartesian product of unrelated components.

| Combination | Decision to make | Example of an observable result |
| --- | --- | --- |
| Same input, new state | Retain, transfer, reinterpret, or constrain its effect | A change of representation preserves the meaningful control relationship |
| Two related entities | Compose effects or keep them independent | A shared process updates both representations without duplicate work |
| Action during transition | Interrupt, retarget, queue, or allow independently | A second action responds from the current visible state |
| Environment changes | Adapt or remain stable deliberately | Geometry adjusts without losing selection or progress |
| Repetition or exploration | Repeat reliably or reveal a meaningful variation | A discovered relationship exposes further depth without burdening ordinary use |

For each promising combination, identify the purpose, trigger, state owner, visible response, invariant, and relevant failure or exit. Select and implement the strongest combinations within scope. Do not force cross-effects between independent tasks or make every state interactive.

## 2. Deliberate passivity and generous visual response

Review naturally plausible opportunities for interaction: approaching, focusing, pressing, dragging, scrolling, editing, repeating, interrupting, exploring, and relevant context changes. Include passive surfaces where the design might reasonably invite action. Decide deliberately whether each meaningful family supports an interaction or remains passive. Group genuinely equivalent cases.

| Surface or action in context | Decision and reason | Visual response or justified absence | Evidence |
| --- | --- | --- | --- |
| Supported direct manipulation | Preserve the user's control of the object | Motion follows input; constraints are communicated | Observe movement and release |
| Passive reading background | Protect selection and reading; scroll belongs to the document | No grab affordance or intercepted gesture | Verify event target and actual scroll behavior |
| Pending or rejected action | Communicate actual state and recovery | Local progress/status or meaningful error | Exercise failure and retry |
| Repeated action with no new result | Keep routine behavior predictable | Existing direct response or clear state; no gratuitous effect | Exercise repeated input |

A visual response is the default for supported input; perceptible changes in geometry, content, material, emphasis, state, or native controls can satisfy it. Add carefully crafted secondary response only when it enriches the primary signal. A reason for omission must be specific to the intention, state, or constraint, not simply implementation convenience. Preserve accessible feedback. Do not manufacture interaction invitations where none belong.

## 3. Inspect at multiple scales

- Optical and material: alignment, glyphs, edges, masks, depth, contrast, light, and surface relationships.
- Momentary: affordance, hover, focus, press, release, rejection, and recovery.
- Continuous: real input direction, speed, constraints, inertia, progress, and interruption.
- Scene: entrances, exits, ownership, attention, layers, and responsive geometry.
- Whole experience: repeated motifs, cross-view state, feature combinations, hierarchy, and primary journeys.
- Time: idleness, repeated use, discovery, return, preference changes, and meaningful history.

These scales are lenses, not a list of effects. Find the gaps that matter to this particular experience.

## 4. Creative pass, craft pass, and re-inspection

Implement the strongest native concept and coherent behavior. Inspect it in its real medium; then deliberately look for overlooked details, shallow responses, unexpressed implications of the concept, incoherent overlaps, and clutter. Select the refinements with genuine experiential value, implement them, and re-inspect. Fix material defects before pursuing optional depth.

Evaluate three journeys when relevant: a first-time visitor who discovers nothing, an ordinary repeat user, and a curious person who tests the world's rules. Keep the first two excellent and the third richly rewarding. A surprise is successful when it adds meaning or delight, makes sense afterward, and does not burden unrelated tasks. Do not use a fixed feature quota or an endless improvement loop. Stop when further changes would have little meaningful benefit or exceed scope.

Report actual runtime evidence separately from source review and subjective design judgment. Use the existing continuity and feedback coverage guides for detailed verification.
