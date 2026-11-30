# Dev Task Router

A user-level Codex skill that splits development work into verifiable assignments and selects models and reasoning effort for coding, visual work, and difficult engineering decisions. The lead integrates and checks the result. Simple tasks stay with the lead.

## Install

In Codex, ask the skill installer:

> Use $skill-installer to install the skill from https://github.com/igstik/dev-task-router/tree/main/dev-task-router

Alternatively, copy the `dev-task-router` directory containing `SKILL.md` into your user-level Codex skills directory (`$CODEX_HOME/skills`, normally `~/.codex/skills`). Start a new Codex session to discover the installed skill.

## Use

> Use $dev-task-router to add a filter to the existing search page. Preserve existing URLs, test the filter logic and verify the mobile layout.

The skill supports implicit selection for matching development tasks. Actual delegation and model overrides depend on the host tools and permissions. The [routing table and workflow](dev-task-router/SKILL.md) describe the defaults and fallback behavior.

## License

[MIT](LICENSE)
