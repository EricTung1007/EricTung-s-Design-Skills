# Agent installation guide

This repository contains two independent Agent Skills. If a user asks you to install EricTung's Design Skills, install both unless they select one.

## Installation procedure

1. Identify the current agent host, target project, and requested installation scope. Use project scope by default; use global scope only if the user requests it or the installation context clearly calls for it. Do not install into unrelated hosts or projects.
2. Inspect the selected skill files and check for existing installations with the same names. Preserve existing customizations unless the user authorizes replacement.
3. If the Skills CLI is available and permitted, use it. For a non-interactive installation, substitute the actual supported agent identifier for `AGENT_ID`:

   ```sh
   npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-intention --skill attention-to-detail -a AGENT_ID -y
   ```

   Add `-g` for global scope. Examples of agent identifiers are `opencode` and `claude-code`. Do not run the placeholder literally. Respect the host's permission prompts and security policies.
4. If the CLI is unavailable, clone the repository or retrieve the selected skill directories using a trusted GitHub connection. Consult the current host documentation for its skill discovery directory. Copy each entire selected directory, preserving its name and `SKILL.md`. Do not paste the skill contents into an unrelated system prompt or overwrite unrelated settings.
5. Verify that each requested `SKILL.md` exists in the actual installation location, that its YAML `name` matches its directory, and that the host recognizes it if discovery can be checked. For CLI installations, `npx skills list` (or `npx skills list -g` for global scope) can help verify the result. Reload the agent session only if the host requires it.
6. Report which skills were installed, the exact paths and scope, and any failed or unverified steps. Do not claim successful installation based solely on downloading the repository.

## Skill inventory

| Name | Source | When to use |
| --- | --- | --- |
| `design-intention` | `skills/design-intention/SKILL.md` | Establish or evaluate the intended experience and derive a coherent design. |
| `attention-to-detail` | `skills/attention-to-detail/SKILL.md` | Refine craftsmanship, interactions, edge cases, and discoverable depth. |

When both are relevant, use `design-intention` first to establish the direction, then use `attention-to-detail` to deepen execution. Read the full applicable skill instructions rather than relying on these summaries. Load the relevant bundled references for substantial interaction or continuity work; each skill remains independently usable. Preserve the full skill directory on installation or update, including its references.

## Maintenance

For CLI installations, use `npx skills check` to check for updates and `npx skills update design-intention attention-to-detail` to update the selected skills. Match the existing installation scope and review conflicts with local changes. For manual installations, retrieve the current upstream files and compare them with the installed copies before replacement.

When contributing changes to this repository, follow [CONTRIBUTING.md](CONTRIBUTING.md). Keep each skill independently installable. Preserve its front matter, and report the actual validation performed.
