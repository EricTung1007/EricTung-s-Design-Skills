# EricTung-s-Design-Skills

Two complementary agent skills for deliberate design, continuity, and exceptional craftsmanship.

Design should produce a particular experience. Its details should reward attention and exploration, rather than merely make the surface look polished.

## Skills

| Skill | Purpose |
| --- | --- |
| [design-intention](skills/design-intention/SKILL.md) | Define the intended experience, then derive design decisions from it. |
| [attention-to-detail](skills/attention-to-detail/SKILL.md) | Pursue unusually detailed craftsmanship, rich interactions, responsive behavior, and discoverable depth. |

Use either skill independently, or use `design-intention` to establish the experiential direction and `attention-to-detail` to refine its execution.

## Installation

Install both with the [Skills CLI](https://github.com/vercel-labs/skills) (requires Node.js/npm):

```sh
npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-intention --skill attention-to-detail
```

Select your agent when prompted. To install only one skill, specify only its name. For example, to install both globally for OpenCode:

```sh
npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-intention --skill attention-to-detail -a opencode -g
```

The CLI also supports Claude Code, Codex, Cursor, and other compatible agents. See its documentation for current agent identifiers and installation options.

### Install through an AI agent

Give your agent this prompt:

```text
Install both skills from https://github.com/EricTung1007/EricTung-s-Design-Skills.
Read AGENTS.md and follow its installation and verification instructions.
```

The [agent installation guide](AGENTS.md) covers discovery, installation scope, manual installation, verification, and updates.

### Manual installation

Clone the repository and copy the selected skill directories from `skills/` into your agent's documented skill directory. Preserve each directory name and its `SKILL.md`. These skills are instruction-only; they have no additional runtime dependencies.

### Updating

If installed via the Skills CLI, run:

```sh
npx skills update design-intention attention-to-detail
```

For manual installations, pull the repository and replace the installed copies after reviewing local changes.

## Usage

- Apply `design-intention` before choosing the visual and behavioral direction for a new experience.
- Apply `attention-to-detail` to refine interactions, transitions, edge cases, and discoverable details.
- Apply both when designing or refining an experience that should feel deliberately authored and reward exploration.

## Contributing

Issues, examples, and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE).
