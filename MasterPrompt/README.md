# MasterPrompt — Build Your Own Multi-Agent QA Station

A hands-on workshop. You paste **11 prompts** into [Claude Code](https://claude.com/claude-code), one after another, and end up with a working AI QA pipeline:

```
Jira story  ->  test plan  ->  requirement analysis  ->  test cases
            ->  Playwright tests  ->  execution  ->  self-healing
            ->  Jira bug tickets  ->  final QA report
```

Each prompt creates **one file**: eight specialist agents under `.claude/agents/`, and finally a **skill** (`.claude/skills/multi-agent-qa/SKILL.md`) that conducts them. When you type `/multi-agent-qa SCRUM-1`, the skill runs the agents in order.

## Open the tabbed guide in your browser

**[Click here to open the interactive guide](https://htmlpreview.github.io/?https://github.com/nikhiljsupekar/AgenticAIQAStation/blob/main/MasterPrompt/student-build-guide.html)**

It opens as a normal web page: one tab per prompt, a Copy button on every prompt, a progress bar, and Back/Next buttons. Nothing to install. (This link uses the free htmlpreview.github.io viewer, because GitHub itself only shows `.html` files as source code.)

## What is in this folder

| File | What it is |
|------|------------|
| [`student-build-guide.md`](student-build-guide.md) | The full guide as one readable page on GitHub. Every prompt is in a copyable block. |
| [`student-build-guide.html`](student-build-guide.html) | The same guide as an **interactive tabbed page**: one tab per prompt, a Copy button, a "Check" list, a progress bar saved in your browser, and Back/Next buttons. |

### Other ways to open the tabbed page

If the link above is ever unavailable, download `student-build-guide.html` (open it on GitHub and click **Download raw file**, or clone this repo) and double-click it. It has no dependencies and works offline.

If you only want to read it, use `student-build-guide.md`. It has all the same prompts, just without the tabs.

## The steps

| # | Prompt | Creates |
|---|--------|---------|
| 0A | Project setup | Playwright + TypeScript project, config, folders |
| 0B | Jira connection check | Nothing. It verifies your Jira connector and tool names. |
| 1 | Test Plan Agent | `.claude/agents/test-planner.md` |
| 2 | Analysis Agent | `.claude/agents/analysis.md` |
| 3 | Test Case Designer Agent | `.claude/agents/test-case-designer.md` |
| 4 | Test Generator Agent | `.claude/agents/test-generator.md` |
| 5 | Test Executor Agent | `.claude/agents/test-executor.md` |
| 6 | Test Healer Agent | `.claude/agents/test-healer.md` |
| 7 | Bug Creator Agent | `.claude/agents/bugcreator.md` |
| 8 | Summary Reporter Agent | `.claude/agents/summary-reporter.md` |
| 9 | The Skill | `.claude/skills/multi-agent-qa/SKILL.md` |

## Before you start

- **Claude Code** installed (CLI or VS Code extension)
- **Node.js 20+** and **git**
- A **Jira Cloud** project with a few stories, each with acceptance criteria. The prompts use project key `SCRUM`. If yours is different, replace `SCRUM` everywhere.
- The **Atlassian (Jira) connector** added to Claude Code. Prompt 0B checks it.
- A **public demo website** to test against. Some sites block headless browsers, so the pipeline checks reachability before generating tests.

## Notes for learners

- **Make the folder first.** Create an empty folder called `MultiAgentQAStation`, open it in Claude Code, then start with Prompt 0A.
- **Go in order.** Later prompts refer to earlier ones. The skill (Prompt 9) comes last because it needs all eight agents to exist.
- **Check each step.** After every agent file, run `/agents` in Claude Code. If the new agent is not listed, restart the session so it reloads `.claude/agents/`.
- **Use your own tool names.** The agent files list the Jira tools each agent may call, such as `mcp__claude_ai_Atlassian_Rovo__getJiraIssue`. Prompt 0B finds the exact names for your connector. If they differ from the guide, use yours.
- **Bugs are filed as Subtasks** in the original setup because that Jira project has no "Bug" issue type. If yours does, adapt Prompt 7.
- **Only To Do stories are picked up.** Jira status is the pipeline's state machine, so a story that is In Progress, In Review or Done is skipped.

## Ideas worth discussing in class

1. Why does every subagent start with a clean context, and what does that force the orchestrator to do?
2. Find three rules that stop the AI from "cheating" (healer, generator, reporter).
3. Why do only two agents get to change Jira status?
4. Why does the healer have a hard retry cap of 2?
5. What ninth agent would you add (performance, accessibility, security)?

## Run it

After Prompt 9, restart Claude Code in the folder and run:

```
/multi-agent-qa SCRUM-1
```

Then check `docs/test-plan.html`, `qa-artifacts/SCRUM-1/`, `tests/regression/SCRUM-1/` and the Playwright report, and confirm the Jira story moved to **Done** or **In Review**.
