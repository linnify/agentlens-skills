# AgentLens Skills

Skills that teach coding agents (Claude Code, Cursor, Codex and others) to connect an AI agent to [AgentLens](https://agentlens.tech), where the people who know your domain review what the agent does and builders improve it from their feedback.

## The `agentlens` skill

| Section | Your coding agent can |
| --- | --- |
| Integration | Add the AgentLens SDK to a Mastra, LangChain/LangGraph, pi, Claude Code (Claude Agent SDK) or OpenTelemetry agent, then run it and check the trace in AgentLens |
| Versions | Run your agent on the version AgentLens holds (its model, instructions and skills), with each trace showing which version ran, and make new versions |
| Knowledge | Pull the Markdown files that guide your agent into a snapshot, a folder or a prompt, and keep them short and right as the agent changes: it edits an area as local files, saves them as a draft you can read in AgentLens, and publishes it when you agree |
| Scores | Send 👍/👎 feedback, ratings and automated checks on traces |
| Reviews | Read what reviewers said about the agent, find the causes and fix them, and write the criteria they grade by |
| Agent description | Write, from the agent's code, how it works for the people who review it |
| Tasks | Add the traces that try no task to the tasks your team defined |
| Experiments | Try a change to the agent against your own dataset and compare it with the run before |
| Evaluations | Build the agent's evaluation harness, run a version on the Dataset your reviewers reviewed, judge the results, and compare them with the version before |
| Privacy | Keep secrets and personal data out of traces, delete a user's or tenant's traces, set retention |
| Agent UI | Build or improve the view AgentLens renders your agent's traces with, from samples of its real traces, and push it from your repository with the `agentlens` CLI |

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), for any coding agent it supports:

```bash
npx skills add linnify/agentlens-skills --skill agentlens
```

As a Claude Code plugin:

```
/plugin marketplace add linnify/agentlens-skills
/plugin install agentlens@agentlens-skills
```

## Before you start

- **An API key.** An owner of your AgentLens organization creates one under **Settings → API keys**. It serves every agent of the organization. Set it as `AGENTLENS_API_KEY`.
- **An agent.** Create it under **Settings → Agents**. Its slug, shown in AgentLens as its **Identifier** (`support_bot`), is how your code names it.
- **The MCP server**, so your coding agent can read traces and reviews and run experiments and evaluations: `https://agentlens.tech/api/mcp`. You sign in to it with your AgentLens account, and the coding agent works with your role. The skill shows how to connect it.

## Contributing

Read [AGENTS.md](./AGENTS.md) before changing the skill.

## License

[MIT](./LICENSE)
