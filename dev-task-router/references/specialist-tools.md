# Specialist tools for browser QA and PR review

## Playwright Test Agents

1. Work from the task's worktree. Prefer the project's pinned Playwright version, test config, seed, and existing agent definitions. Run the app against an authorized test environment with controlled test data.
2. Prefer the installed user-level roles when the project has no definitions. For project-specific agents, run `npx playwright init-agents --loop=codex` using the project's installed Playwright version when changes to the test setup are in scope. Review the generated seed and configure it to open the test app. A seed intended to initialize the app should use the app's test URL or the project's configured baseURL.
3. When named roles cannot be selected, use the project's test runner in the QA worker. Use the matching installed role definition as task guidance when available. On hosts with the shared installation, the Playwright CLI entry point is `$CODEX_HOME/tools/playwright-test-agents/node_modules/playwright/cli.js`, and its Chromium binaries are under `$CODEX_HOME/tools/playwright-test-agents/browsers`. Set `PLAYWRIGHT_BROWSERS_PATH` to that directory when using the shared CLI. Use the project's version and matching browsers when its configuration needs them.
4. Record which user scenarios actually ran, where they ran, and which SHA they exercised. Say when the backend used mocks or the browser used mobile emulation. Include the failing assertion and a trace or screenshot when available.

[Official Playwright Test Agents](https://playwright.dev/docs/test-agents)

## PR-Agent

For another Codex installation that supports named roles, copy the [reviewer role](pr-agent-reviewer.toml) to the user-level Codex agents directory as `pr_agent_reviewer.toml`. Install the CLI or pull the official image and configure an authorized model provider.

Use the installed CLI or the local official Docker image `pragent/pr-agent:latest`. Use the exact PR base/head with PR metadata from the GitHub connector when available. Export `git diff --merge-base <base-sha> <head-sha>` as a unified patch outside the checkout and pass it to the reviewer. Supply the configured model provider through the caller's existing secret mechanism. For OpenAI, the Docker container uses `OPENAI__KEY`. For another provider, use its documented settings.

- Local CLI with a UTF-8 diff file uses `pr-agent --diff-file <path> review`.
- Docker from PowerShell uses `Get-Content -Raw -Encoding utf8 -LiteralPath $diffPath | docker run --rm -i --pull=never -e OPENAI__KEY -e PUSH_OUTPUTS__ENABLE=false pragent/pr-agent:latest --stdin review`. Set the shell's native-pipe encoding to UTF-8 if required. For a different model provider, pass its configured variables instead.
- Plain-diff mode returns the review locally without a GitHub token. Use the authorized model endpoint for the repository's data and keep secrets out of prompts and logs. If the provider is missing or the run fails, return the Codex review as a fallback and state that PR-Agent did not complete. Check for omitted or clipped files before treating its output as coverage of the whole PR.

[PR-Agent plain-diff mode](https://docs.pr-agent.ai/usage-guide/plain_diff_mode/) · [PR-Agent model configuration](https://docs.pr-agent.ai/usage-guide/changing_a_model/)
