# EricTung-s-Design-Skills

One unified agent skill for distinctive visual design, strong design intention, exceptional craft, generous visual feedback, and continuous interaction.

**Every design decision has a reason, intention, and function.** Beauty, emotion, play, and discovery count. **Every meaningful interaction or omission is deliberate.** Give supported actions purposeful visual feedback. Seek repeated surprises through exploration, not a pile of always-visible effects.

## Design Craft

[design-craft](skills/design-craft/SKILL.md) is the canonical skill. It combines art direction, generative design grammar, interaction composition, meticulous visual detail, motion craft, and evidence-based delivery in one workflow. Use it before implementation, not merely for a retrospective audit.

Install the entire skill directory with its bundled references. Load the references relevant to the task; the core is intentionally concise without reducing the design requirements. The complete pre-consolidation intention and detail methods are preserved in [Intention method](skills/design-craft/references/intention-method.md) and [Detail method](skills/design-craft/references/detail-method.md), alongside [Motion craft](skills/design-craft/references/motion-craft.md). These are active, task-relevant requirements, not archival examples. No portfolio motif, visual style, framework, or runtime dependency is required.

## Installation

Using the [Skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-craft
```

For example, for OpenCode at global scope:

```sh
npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-craft -a opencode -g
```

Select the appropriate agent and installation scope. See [AGENTS.md](AGENTS.md) for installation and verification. For manual installation, copy the entire `skills/design-craft/` directory into the host's documented skill directory.

### Updating and migrating

New installations should use only `design-craft`. The former names `design-intention`, `attention-to-detail`, and `portfolio-animation-craft` remain compatibility entries for existing installations. They defer to the canonical skill when available. Do not activate all four for the same task. Install the canonical skill and retire redundant old installations at the same scope only with appropriate authorization; preserve local customizations.

For CLI-installed skills, use `npx skills check` and the CLI's supported update workflow. For manual installations, compare the upstream and installed copies before replacing them.

## Usage

Give the agent the actual design goal, subject, constraints, and any useful existing assets. For example: "Use design-craft to redesign this experience so it has a strong point of view, generous visual feedback, and meaningful surprises without crowding. Implement and verify the result."

The core directs the agent to explore actual visual compositions, choose the strongest direction, derive related behaviors from the subject, build and inspect the experience, and correct material failures before delivery. Narrow fixes use proportionate checks; explicit audit-only requests remain read-only.

## Evaluation

See [the evaluation protocol](evals/README.md), [output quality cases](skills/design-craft/evals/evals.json), and [trigger cases](skills/design-craft/evals/eval_queries.json). These are test definitions, not claims of measured improvement. Compare real outputs with and without the skill or against an older version.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
