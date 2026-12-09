# Pre-delivery quality gates

Use for substantial authorized design and implementation work. The purpose is to catch weak ideas, shallow execution, and integration failures before the user receives a purportedly finished design. Internal experimentation is expected; the user is not the agent's routine quality-control loop. These gates are internal acceptance checks, not mandatory user approvals or a required number of iterations.

## Gate 1: Direction

Identify what the person should encounter, feel, understand, and be able to do. Establish the project-specific generative grammar and the observable criteria for the requested change. Compare plausible directions and reject those that are interchangeable, incoherent, too shallow for the brief, or visually crowded.

For expressive work, establish how the first impression, ordinary use, visual feedback, surprising discoveries, deliberate passivity, and coherent behavior across views serve the same intention. Identify the hardest conceptual and engineering uncertainty. Do not accept a direction on the strength of its name, a written rationale, or a decorative effect. Respect settled decisions and do not reopen the direction of a narrow fix without cause.

## Gate 2: Working proof

Build a small integrated slice of the defining experience when practical. Use actual content, interactions, and the intended rendering medium, including the relevant viewport or input constraints. Demonstrate the risky behavior, not merely a mock of its appearance. Inspect it directly. When it contradicts the intended experience, improve or replace the mechanism before proliferating it across the product.

A slice is not a release, a promise of quality across the whole product, or an obligation to create a disposable prototype for every small revision. Existing verified behavior can serve as proof for unchanged mechanisms.

## Gate 3: Integration

For each coherent implementation increment, inspect consumers of changed state, structure, selectors, styling, event dispatch, geometry, and other affected contracts. Test the changed behavior and relevant siblings; use real input and runtime error checks where applicable. Preserve existing capabilities and keep a recoverable working state. Fix failing integration checks before treating an increment as accepted.

Do not replace meaningful interaction with silence or generic effects as a shortcut. Deliberate non-interactivity needs a reason grounded in the experience. Review supported actions and contextual combinations for truthful, generous visual feedback, continuity, and attention priority.

## Gate 4: Whole-experience acceptance

Self-review before delivery. Use the actual user journey, not only the source or final screenshot:

- First encounter: is the intention immediately perceptible and distinctive, and does the composition communicate it?
- Ordinary use: are navigation, content, controls, state, and visual feedback reliable and coherent across the affected views?
- Exploration: do relevant discoveries and combinations reward attention without cluttering the ordinary experience?
- Craft: are optical details, continuous motion, input routing, shared identity, interruption, reversal, responsive geometry, and cleanup coherent at the relevant scales?
- Reliability: do relevant builds, targeted regressions, browser/runtime checks, and required release checks actually pass? Check the exact candidate revision where possible. A successful deployment is not evidence that the product passed these checks.

Distinguish confirmed failure, unverified evidence, intentional exception, and optional enhancement. A subjective design judgment must be identified as such; do not invent audience measurements or numerical scores. When a material gate fails, correct the cause, repeat the relevant checks, and inspect the result again within the same authorized task while useful work is possible. Do not lower the requested standard to obtain a passing label. Do not pursue unrelated improvements or unlimited iteration.

## Gate 5: Delivery and release

| State | Appropriate handling |
| --- | --- |
| Accepted | Deliver the requested result, actual evidence, and material limitations; release only when authorized and required checks pass. |
| Work in progress | Use a working branch, local preview, or draft PR for investigation and CI where appropriate; do not represent it as complete. |
| Known material failure | Correct and retest within scope; do not mark ready, merge, publish, or deploy as a completed result while the failure remains. |
| Essential validation unavailable or pending | Seek a permitted alternative (for example an existing CI browser job or preview). If still blocked, retain safely staged work where feasible, explicitly report incomplete/unverified status, and identify the concrete missing evidence. |

Do not bypass branch protection or publish a failed candidate merely to obtain a live preview. If the user explicitly requests an experimental preview, label it as such, keep it separate from a completed release when possible, and respect required checks and permissions. Do not add deployment infrastructure or alter release policies without a concrete need and appropriate authorization. Never claim future work will occur automatically unless an actual authorized workflow provides it.

## Scope

For a narrow change, use a proportionate version of the same gates: intended behavior, relevant implementation and regression, verification, delivery. A self-audit of unfinished authorized implementation is a correction gate, not automatically a read-only task. For an explicit audit-only or standalone audit task, inspect and report without unauthorized changes. For a concept-only task, deliver the requested concept with its validation limits; do not claim an implementation exists. A genuine tool, access, scope, or resource blocker is a reason to report incomplete work, not a reason to invent evidence.

The deliverable is the experience itself and evidence of its quality. Keep review notes lightweight, reuse existing project artifacts, and make substantive improvements rather than producing a ritual checklist.
