---
name: dev-task-router
description: Coordinate software development tasks across Codex subagents. Use when a feature, browser QA, design, debugging task, or PR review would benefit from independently verifiable work or a specialized model, or when the user asks for model routing.
---

# Dev Task Router

The lead owns the outcome. Identify the acceptance checks, dependencies, and any project-required approval points. Keep a small, well-defined edit local. For substantial work, delegate independently verifiable pieces when specialization or parallelism is worth the extra context. A plan, implementation, and review can be successive stages of one assignment.

## Choose the worker

Use the user's requested model and effort when specified. Otherwise use the following starting points from [OpenAI model selection](https://developers.openai.com/api/docs/guides/model-selection), adapted for development. Select from models and effort levels actually offered by the running delegation tool.

| Work | Starting model | Effort |
| --- | --- | --- |
| Routine bounded edits, known test commands, release notes from a diff | GPT-6.2 Sol | low |
| Feature plan, implementation, API integration, test design, ordinary review | GPT-6.2 Sol | medium |
| Cross-component design, regression diagnosis, compatibility analysis | GPT-6.2 Sol | high |
| Mockups grounded in existing UI, screenshot comparison, browser walkthrough | GPT-6.1 Terra | medium |
| Hard-to-reverse design, data migration, complex concurrency or critical review | GPT-6.2 Astra | high |

Spend extra reasoning on the decision carrying uncertainty. After that decision is settled, routine implementation can use the standard coding model. Use higher supported efforts only for a specific unresolved question. When a preferred ID is unavailable, select the nearest supported model by capability or use the current model. Disclose material fallbacks. If delegation is unavailable or prohibited, complete feasible work locally.

## Delegate and integrate

- Apply the active project instructions, including any approvals before coding or UI implementation. Workers inherit the scope and restrictions of the actual task.
- Spawn a worker when a new assignment needs one. Reuse its context for compatible follow-ups. In Codex environments exposing `collaboration.spawn_agent`, pass the supported model ID and `reasoning_effort`. Use `fork_turns: "none"` for overrides where required. On other hosts, use their documented equivalent.
- Give each worker a compact brief with the goal, relevant paths or artifacts, applicable instructions, ownership, dependencies, and a verifiable result. Pass the needed facts from the conversation. Keep credentials and unrelated chat history out of briefs.
- Parallelize independent pieces within available slots. Give overlapping files one writer at a time. Sequence reviews and UI walkthroughs after their inputs exist. Keep delegation at the lead unless a nested assignment has a concrete benefit and is authorized.
- Ask workers to return changed files or findings, checks actually run, and remaining uncertainty. Inspect the combined change, verify the user-facing scenario and resolve conflicting findings. If a check fails, send the failing example to the worker best placed to fix it. Avoid repeating the whole investigation.
- Measure efficiency by work through acceptance, including retries. Report observed checks and material limitations. Quote token or time savings only when measured.

## Route browser QA and PR reviews

- **Browser checks for a new or changed web flow → Playwright Test Agents.** Give the worker the worktree, commit SHA, running test URL, expected behavior, and fixture or test-account instructions. Reuse the project's browser suite and run the relevant tests first when coverage already exists. Use `playwright_test_planner` for a focused browser walkthrough and scenario plan, `playwright_test_generator` when the task needs executable regression tests, and `playwright_test_healer` when an existing test breaks. Have Healer preserve assertions and report application defects separately. Return pass/fail with the tested SHA, environment, and available evidence.
- **Pull request or branch diff review → the `pr_agent_reviewer` worker running PR-Agent.** Compare the intended base and head. Prefer PR-Agent's plain-diff mode for review in chat or before merge. Verify actionable findings against the checkout and report file, line, impact, and reviewed SHA. Use any separately authorized GitHub publishing workflow only when asked to post results.
- Prefer the named Playwright role if the host exposes it. If the host offers only general subagents, assign an appropriately modeled worker the same scope and tell it which specialist tool to run. If a tool or credential is unavailable, continue with the feasible browser suite or Codex review and explicitly report what ran.

Read [Specialist tools](references/specialist-tools.md) for setup, invocation, and evidence requirements when either route applies.

## Report subagent work

At the end of the task, include a short Markdown table in the final chat reply with one row per subagent created. Use the columns Subagent, Model, Reasoning effort, and Assigned work. Use the actual model and effort used for each subagent, including fallbacks. Mark unavailable settings as unknown. For a reused subagent, summarize its assignments in the same row. If no subagents were created, say so in one sentence.
