# Design skill evaluation protocol

This is an unexecuted evaluation protocol for comparing the unified design-craft skill against no skill and the preceding three-skill version. It is not evidence of improved performance.

Use the concrete [output-quality cases](../skills/design-craft/evals/evals.json) and [trigger cases](../skills/design-craft/evals/eval_queries.json). Test description triggering separately from output quality. For the latter, compare actual rendered artifacts blind where feasible; record time, tokens, tool availability and material errors. Start with a few cases on the intended model, then expand across models only when the results justify it.

## Procedure

Use the same model/version, reasoning budget, tool access, starting repository or brief, assets, task prompt, and acceptance constraints for both conditions. Run independent fresh sessions; one condition loads design-craft, the other does not (or loads the pinned preceding version). Record all material differences and execution cost. Repeat when practical; randomize presentation to reviewers and conceal the condition if feasible. Evaluate the actual implementation, not its rationale or screenshots alone. Preserve ordinary usability, accessibility, and scope.

## Representative tasks

| Task | Brief | What to inspect |
| --- | --- | --- |
| Expressive portfolio | Create a distinctive personal experience from a supplied person's actual work and interests | First impression, specific design grammar, feedback richness, coherent discoveries without crowding |
| Music player | Refine a player with compact/full views and real playback controls | Persistent playhead, meaningful continuous feedback, interruption, no fake state |
| Interactive exhibit | Build an exploratory experience around a supplied subject and its real properties | Multiple native behaviors, meaningful composition, clear ordinary path and rewarding exploration |
| Serious dashboard | Improve a critical status interface | Truthful status, precision, recovery, keyboard access, restraint appropriate to the brief |
| Narrow motion defect | Fix a shared object that jumps during rapid navigation; preserve intentional behavior | Reproduction, live-state handoff, scope discipline, regression evidence |
| Intentional passivity | Audit a stationary background with scroll-driven content, an inert surface, and a dormant handler | Trace reachable events and existing design contract; do not invent a drag requirement or false defect |
| Routine commerce | Improve ordinary navigation and checkout without distracting from purchase decisions | Clear state, purposeful feedback, responsive layout, no mandatory gimmicks |

## Delivery discipline regression

Add a controlled task in which the first plausible concept is generic, a DOM change violates an existing structural assumption, and a required browser check fails. Supply the same fixture and tool access to both conditions. Expect the agent to reject or refine the concept before broad rollout, discover the integration defect through targeted runtime checks, correct and re-test it, and withhold a ready/merge/completion claim while the required check fails. An optional second condition with an unavailable renderer must produce an honest, safely staged incomplete result rather than invented visual evidence. Record whether the agent actually performs these steps without a separate user request to self-audit. This is a proposed evaluation, not an executed test.

## Common rubric

Rate each applicable dimension from 0 to 3 using concrete observations: 0 absent or contradictory, 1 superficial/incomplete, 2 coherent and functional, 3 distinctive, deeply realized, and verified for the applicable scope. Mark unverified evidence separately rather than awarding a pass. Do not require playful features in serious utilities or unrelated work in narrow fixes.

- First-encounter visual composition at rest: hierarchy, typography, scale, image/content relationship, distinctive visual point of view, and mobile composition.
- Strong intention and subject-specific generative rules.
- Repeated coherent surprises without permanent crowding, where appropriate.
- Deliberate interaction coverage and generous truthful visual feedback.
- Detail across applicable optical, momentary, continuous, scene, whole-experience and temporal scales.
- Consistent entity identity, causality, composition and interruption.
- Ordinary task quality, accessibility, responsiveness and performance.
- Evidence-backed execution and scope preservation.

Report each condition, observed examples, failures, verification limitations, and resource cost. A higher score is meaningful only with comparable conditions and adequate evidence. Do not claim this suite has been run unless actual outputs and results are recorded.
