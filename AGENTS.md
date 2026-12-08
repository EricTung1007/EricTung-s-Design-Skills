# Agent installation guide

This repository contains three independent Agent Skills. If a user asks you to install EricTung's Design Skills, install all three unless they select specific skills.

## Installation procedure

1. Identify the current agent host, target project, and requested installation scope. Use project scope by default; use global scope only if the user requests it or the installation context clearly calls for it. Do not install into unrelated hosts or projects.
2. Inspect the selected skill files and check for existing installations with the same names. Preserve existing customizations unless the user authorizes replacement.
3. If the Skills CLI is available and permitted, use it. For a non-interactive installation, substitute the actual supported agent identifier for `AGENT_ID`:

   ```sh
   npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-intention --skill attention-to-detail --skill portfolio-animation-craft -a AGENT_ID -y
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
| `portfolio-animation-craft` | `skills/portfolio-animation-craft/SKILL.md` | Refine motion-intensive interactions, perceptual continuity, input ownership, synchronized layers, and interruption across interactive experiences. |

When the core skills are relevant, use `design-intention` first to establish the direction, then use `attention-to-detail` to deepen execution. For motion-intensive work, also use `portfolio-animation-craft`; derive its applicable motion rules from the actual project's intent, interaction contracts, and evidence. Share the intention, transition map, and verification evidence. Read the full applicable skill instructions rather than relying on these summaries. Load the relevant bundled references for substantial interaction or continuity work; each skill remains independently usable. Preserve the full skill directory on installation or update, including its references.

For substantial expressive work, apply the generative design grammar and interaction composition references. The expected result is distinctive, deeply crafted, full of coherent surprises without crowding, and generous with purposeful visual feedback. Deliberately decide which plausible interactions to support or omit; preserve the project's own rules. For narrow revisions, apply only the relevant parts of the method. Do not mistake a passing build or a written rationale for demonstrated experience quality.

## Execution and delivery discipline

Apply the installed skills from the start of an authorized implementation task. Establish the intention and acceptance conditions, validate the risky behavior in a working slice where practical, implement and inspect coherent increments, self-review, correct, and verify before delivery. Internal prototypes may fail; failed prototypes are not completed results. Use the attention-to-detail [pre-delivery quality gates](skills/attention-to-detail/references/pre-delivery-quality-gates.md) when available. Do not mark ready, merge, publish, or deploy a supposedly completed change with known material defects or missing/failed essential validation. Stage incomplete work safely and identify genuine blockers; do not ask the user to initiate routine self-audits or approve every creative decision. Match the process to the requested scope; audit-only tasks remain read-only unless implementation is authorized.

## Maintenance

For CLI installations, use `npx skills check` to check for updates and `npx skills update design-intention attention-to-detail portfolio-animation-craft` to update the selected skills. Match the existing installation scope and review conflicts with local changes. For manual installations, retrieve the current upstream files and compare them with the installed copies before replacement.

When contributing changes to this repository, follow [CONTRIBUTING.md](CONTRIBUTING.md). Keep each skill independently installable. Preserve its front matter, and report the actual validation performed.
