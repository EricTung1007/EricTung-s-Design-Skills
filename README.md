# EricTung-s-Design-Skills

Three complementary agent skills for deliberate design, continuity, and exceptional craftsmanship.

Design should produce a particular experience. Its details should reward attention and exploration, rather than merely make the surface look polished.

**Every design decision must have a reason, an intention, and a function.** This is a Bauhaus-informed, purpose-led approach: form and behavior follow the intended contribution, with art, craft, and technology working together. Function includes practical use, communication, beauty, emotion, narrative, and play. This is a design method, not a requirement for minimalism or a particular aesthetic.

**Every interaction must have feedback, or a specific, explicitly stated reason for its absence.** Feedback can be subtle or spectacular, but must communicate something real or intentionally expressive and obey the experience's logic. Seek surprising, unusually rich behavior without cramming the interface: depth is revealed through interaction and exploration, not a pile of always-visible effects.

An experience has continuity: things that are meant to persist keep their identity, actions have reasons, and every supported transition deserves the same care as the default state. These skills turn that philosophy into design decisions, implementation rules, and observable verification criteria. They are portable across projects, media, and frameworks; no particular visual style, animation, or feature is mandatory.

For expressive work, the target is a strong design intention, exceptional attention to detail, and an experience full of surprises without being crammed with them. Derive a generative design grammar from the subject, compose meaningful interactions within existing surfaces, and iterate on the actual experience. Every meaningful decision to leave an element non-interactive should be deliberate; supported input receives purposeful visual feedback by default. Quiet and non-interactive states remain valid when they serve a specific intention.

## Skills

| Skill | Purpose |
| --- | --- |
| [design-intention](skills/design-intention/SKILL.md) | Establish the intended experience, internal logic, purposeful behavior, and coherent design decisions. |
| [attention-to-detail](skills/attention-to-detail/SKILL.md) | Pursue unusually detailed craftsmanship, persistent identity, causal and interruptible transitions, responsive behavior, and discoverable depth. |
| [portfolio-animation-craft](skills/portfolio-animation-craft/SKILL.md) | Apply purposeful motion, perceptual continuity, input ownership, choreography, and responsive animation across interactive experiences. |

Use each skill independently, or use `design-intention` to establish the experiential direction and `attention-to-detail` to refine its execution. Add `portfolio-animation-craft` when motion or state transitions require specialized treatment. The installation name is retained for compatibility; the skill applies to any interactive experience. Derive project-specific rules from that project's own intent and contracts.

## Installation

Install all three with the [Skills CLI](https://github.com/vercel-labs/skills) (requires Node.js/npm):

```sh
npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-intention --skill attention-to-detail --skill portfolio-animation-craft
```

Select your agent when prompted. To install only one skill, specify only its name. For example, to install all three globally for OpenCode:

```sh
npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-intention --skill attention-to-detail --skill portfolio-animation-craft -a opencode -g
```

The CLI also supports Claude Code, Codex, Cursor, and other compatible agents. See its documentation for current agent identifiers and installation options.

### Install through an AI agent

Give your agent this prompt:

```text
Install all three skills from https://github.com/EricTung1007/EricTung-s-Design-Skills.
Read AGENTS.md and follow its installation and verification instructions.
```

The [agent installation guide](AGENTS.md) covers discovery, installation scope, manual installation, verification, and updates.

### Manual installation

Clone the repository and copy the selected skill directories from `skills/` into your agent's documented skill directory. Preserve each directory name and its `SKILL.md`. These skills are instruction-only; they have no additional runtime dependencies.

### Updating

If installed via the Skills CLI, run:

```sh
npx skills update design-intention attention-to-detail portfolio-animation-craft
```

For manual installations, pull the repository and replace the installed copies after reviewing local changes.

## Usage

- Apply `design-intention` before choosing the visual and behavioral direction for a new experience.
- Apply `attention-to-detail` to refine interactions, transitions, edge cases, and discoverable details.
- Apply the two core skills when designing or refining an experience that should feel deliberately authored and reward exploration.
- Apply `portfolio-animation-craft` for motion-intensive work, using the same intention, transition map, and verification evidence rather than duplicating audits.

For complex work, the core skills include focused references: [Intent in action](skills/design-intention/references/intent-in-action.md) and [Continuity and verification](skills/attention-to-detail/references/continuity-and-verification.md). The examples illustrate transferable reasoning and regression checks, not a feature checklist. See [Feedback and surprise coverage](skills/attention-to-detail/references/feedback-and-surprise.md) for the universal feedback audit, deliberate omissions, layered discovery, and runtime checks. A successful build alone is not evidence that an interaction feels coherent.

## Delivery standard

The skills apply before and during implementation, not just to post-delivery audits. Substantial expressive work uses an intention gate, a working proof of the defining behavior, incremental integration checks, and a pre-delivery self-review/correction loop. A failed review, failed required checks, or missing essential visual/runtime evidence prevents a claim of completion; incomplete work may remain on a working branch for testing. See [Pre-delivery quality gates](skills/attention-to-detail/references/pre-delivery-quality-gates.md). Narrow tasks use proportionate checks and audit-only requests do not authorize changes.

## Evaluation

See the [evaluation protocol](evals/README.md) for comparable skill-on/skill-off tasks and an evidence-based rubric. The protocol is not a claim of measured performance.

## Contributing

Issues, examples, and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
