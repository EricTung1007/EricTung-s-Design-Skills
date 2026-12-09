# Contributing

Open an issue to report a problem, propose an improvement, or share a reproducible example. Pull requests are welcome.

When changing a skill:

- Explain the problem with the current instructions and the behavior the change should produce.
- Keep design-craft as the single canonical workflow, preserve valid YAML front matter, and keep legacy compatibility entries thin. Consolidate repetition without removing or weakening distinct design requirements. When compressing instructions, trace existing requirements to the revised core or an explicitly invoked bundled reference; disclose any intentional behavior changes and obtain authorization before reducing the user's established requirements.
- Prefer precise, actionable guidance over generic design advice or mandatory stylistic preferences.
- Test changes against the [evaluation protocol](evals/README.md), including actual visual comparison where applicable. Keep triggering accuracy separate from output quality and report observed behavior, execution cost, and limitations; do not claim tests you did not run.
- Preserve the user's brief, accessibility, essential functionality, and safety constraints.
- Keep unrelated changes out of the pull request.
