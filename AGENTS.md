# Agent installation guide

Install the canonical `design-craft` skill when a user requests EricTung's Design Skills. The three older names are legacy compatibility entries; do not install or load all four by default.

## Installation

1. Identify the agent host, target project, and requested scope. Prefer project scope unless global scope is requested or clearly intended. Preserve existing customizations and unrelated settings.
2. Inspect `skills/design-craft/SKILL.md` and its bundled references. If a compatible Skills CLI is available and permitted, substitute the real agent identifier:

   ```sh
   npx skills add EricTung1007/EricTung-s-Design-Skills --skill design-craft -a AGENT_ID -y
   ```

   Add `-g` only for global scope. Examples of agent identifiers are `opencode` and `claude-code`; do not run the placeholder literally. Respect host permissions.
3. Otherwise retrieve the directory using a trusted source and copy the entire `skills/design-craft/` directory into the documented discovery directory. Do not paste the skill into unrelated system prompts.
4. Verify the actual installed `SKILL.md`, matching folder/name, bundled reference paths, and recognition by the host if possible. For CLI installations, `npx skills list` (or `npx skills list -g`) can help.
5. Report the actual path, scope, and any failed or unverified steps. Do not claim installation from downloading alone.

## Migration and maintenance

Existing installations of `design-intention`, `attention-to-detail`, or `portfolio-animation-craft` can keep working. Install `design-craft` at the appropriate scope and use it as the sole authoritative workflow; retire redundant legacy copies only when authorized. Never delete local customizations without permission. Use `npx skills check` and the supported update command for CLI installations; compare upstream and installed files for manual installations.

## Execution

Use [design-craft](skills/design-craft/SKILL.md) before and during authorized implementation. Read only the bundled references relevant to the task. For substantial expressive work, compare actual visual hypotheses and prove the strongest concept before broad rollout. Build rich subject-derived behavior, inspect the actual artifact, and correct material failures before delivery. A self-audit during unfinished authorized implementation is part of the correction loop; explicit audit-only requests remain read-only. Preserve the user's goal and release authority. Do not treat a successful build or a rationale as design acceptance.

Follow [CONTRIBUTING.md](CONTRIBUTING.md) when changing the skill. Keep the canonical skill self-contained and concise; do not add redundant core instructions to its references.
