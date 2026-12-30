---
name: agentlens
description: >-
  Connect an AI agent to AgentLens and work with its data. Use when adding the AgentLens SDK (@linnify/agentlens-mastra, -langchain, -otel, -client, -pi, -claude) to an agent, running an agent on the version AgentLens holds (its model, instructions and skills, pulled with client.versions.get() or AgentLensVersions) instead of prompt and skill files in the repository, making a new version or an experiment version, pulling, writing or editing the agent's knowledge, or drafting a change to it (the folders of Markdown files on the flows it must handle, pulled with client.knowledge.pull()), sending scores such as 👍/👎 user feedback or automated checks, reading an agent's traces and reviews through the AgentLens MCP server to fix what reviewers flagged, adding traces to the tasks the agent should be able to do, setting the review criteria and agent type reviewers grade traces by, writing the agent's description reviewers read ("How this agent works"), trying a change to the agent against a local dataset as an experiment, building or running an evaluation harness, judging its results and comparing an evaluation with the one before, deleting an end user's traces, running AgentLens Studio on the developer's machine (agentlens login, agentlens studio) to try changes locally and push them or send traces to AgentLens, or building the UI AgentLens renders an agent's traces with ("build the UI for my agent", "render my agent's traces", "improve the trace page") and pushing it with the agentlens CLI (@linnify/agentlens-ui, @linnify/agentlens-cli). Use it whenever a task mentions AgentLens, its SDK, its API key, its versions, its knowledge, its reviews, its experiments, its evaluations, its studio or an agent's UI.
allowed-tools:
  - WebFetch(domain:unpkg.com)
  - mcp__agentlens__list_organizations
  - mcp__agentlens__list_agents
  - mcp__agentlens__get_agent
  - mcp__agentlens__list_agent_ui_versions
  - mcp__agentlens__list_traces
  - mcp__agentlens__get_trace
  - mcp__agentlens__get_observation
  - mcp__agentlens__search_trace
  - mcp__agentlens__list_reviews
  - mcp__agentlens__get_review
  - mcp__agentlens__list_tasks
  - mcp__agentlens__get_review_criteria
  - mcp__agentlens__get_agent_guide
  - mcp__agentlens__list_versions
  - mcp__agentlens__get_version
  - mcp__agentlens__get_instructions
  - mcp__agentlens__list_skills
  - mcp__agentlens__get_skill
  - mcp__agentlens__list_knowledge
  - mcp__agentlens__get_knowledge
  - mcp__agentlens__get_knowledge_draft
  - mcp__agentlens__pull_knowledge
  - mcp__agentlens__list_dataset_items
  - mcp__agentlens__get_dataset_item
  - mcp__agentlens__list_evaluations
  - mcp__agentlens__get_evaluation
  - mcp__agentlens__get_evaluation_result
  - mcp__agentlens__compare_evaluations
  - mcp__agentlens__list_experiments
  - mcp__agentlens__get_experiment
  - mcp__agentlens__list_experiment_items
  - mcp__agentlens__compare_experiments
  - mcp__agentlens__pull_agent
  - mcp__agentlens-studio__list_agents
  - mcp__agentlens-studio__get_agent
  - mcp__agentlens-studio__list_traces
  - mcp__agentlens-studio__get_trace
  - mcp__agentlens-studio__get_observation
  - mcp__agentlens-studio__list_experiments
  - mcp__agentlens-studio__get_experiment
  - mcp__agentlens-studio__list_experiment_items
  - mcp__agentlens-studio__compare_experiments
  - mcp__agentlens-studio__list_versions
  - mcp__agentlens-studio__get_version
  - mcp__agentlens-studio__get_instructions
  - mcp__agentlens-studio__list_skills
  - mcp__agentlens-studio__get_skill
---

# AgentLens

AgentLens is where the people who know a domain review what an AI agent does. The agent sends its traces; reviewers grade them against the agent's criteria and comment right on the output; an owner decides each reviewed trace, and the ones approved or marked Needs improvement become items in the agent's Dataset; builders improve the agent, check the change against that Dataset with an evaluation, and the next traces are reviewed again.

## How AgentLens is organized

| Concept | What it is |
| --- | --- |
| Organization | A team's workspace: its agents, members and API keys. AgentLens support adds its members (support@agentlens.tech, with each person's name, email and role); nobody adds them in the web app. An owner then gives a member an agent under that agent's **Settings → Members** (**Add member**). |
| API key | Belongs to the organization and serves all of its agents. An owner creates it under **Settings → API keys**; it is shown once. |
| Agent | One AI agent, named in code by its **slug**: lowercase letters, digits and underscores, up to 64 characters (`support_bot`). AgentLens shows the slug as the agent's **Identifier**. Every trace and score names its agent's slug, and AgentLens rejects a slug it doesn't know. |
| Trace | One run of the agent: what it was asked (input), what it answered (output) and the steps in between. Reviewers read the input and output. |
| Observation | One step of a trace: `agent` (an agent or sub-agent run), `generation` (a model call, with model, tokens and cost), `tool` (a tool call) or `span` (anything else). |
| Session | The conversation a trace belongs to. With **Multi-turn conversations** on, a session's traces are reviewed together, turn by turn. |
| User | The end user a trace ran for. Their traces can be filtered and deleted by it. |
| Tenant | The customer or workspace a trace ran for. With **Multi-tenant** on, each trace shows its tenant, with a filter and usage per tenant. |
| Environment | Where the trace was sent from: `production`, `staging`… |
| Score | A named value on a trace or one of its steps: user feedback, an automated check. |
| Task | Something the agent should be able to do, with what is expected of it in Markdown. Reviewers and evaluations judge the answer against it. A trace tries one task or none. |
| Review | One reviewer's grades and comments on one trace: **Requested**, **In progress**, then **Submitted**. A trace can have several reviews, one per reviewer. |
| Decision | What an owner makes of a trace after reading its reviews: **Approved**, **Needs improvement** or **Dropped**. Approving it or marking it Needs improvement needs a submitted review and puts it in the Dataset. |
| Agent description | How the agent works, in plain words for its reviewers: **Settings → How it works**, opened from **How this agent works** on a review. |
| Dataset item | A reviewed trace kept as a case: **Approved** when its output is the expected answer, **Open** when an owner marked it Needs improvement, **Dropped** when it no longer runs. |
| Version | A setup of the agent that AgentLens holds: a model with its settings, one instructions version, and a set of skill versions and knowledge areas, with a name (`v1.5`). Labels point at one version each: the agent runs the version a request names, else the one labeled `production`. Each trace shows which version ran it. |
| Instructions | The agent's system prompt, in numbered versions (`#14`) that never change: an edit is a new number. Its `{{variable}}` placeholders are filled by the agent when it runs. |
| Skill | A `SKILL.md` with its references, scripts and assets, in numbered versions (`#3`) that never change. A version of the agent runs a set of skills. |
| Knowledge | Markdown files that guide the agent through its work, such as the flows it must carry out, as **areas**: folders with a `KNOWLEDGE.md`, in numbered versions (`#4`) that never change. An area can also have one **draft**, which agents never get until it is published as the next number. The agent's code pulls the files and places them where the agent reads them. |
| Evaluation | One run of a version on the Dataset, executed by the agent's own **harness**. An approved item passes when the new answer is the same as the expected one, an open item when the new answer fixes what the reviewers flagged. |
| Experiment | One run of the project's own local dataset against a change to the agent, started from a script. Each case is an item with its input, context, trace and scores. It can run an **experiment version**, made for it from code or over MCP, whose new instructions and skill files are drafts until **Save as version**. |
| Agent UI | The React view AgentLens renders an agent's traces with, in reviews, the trace list and evaluation results. It lives in the team's repository, one folder per agent named by its slug, and is pushed with the `agentlens` CLI. AgentLens keeps every pushed version and renders the active one; without one, its generic view. |

Traces of experiments and evaluations stay out of the normal trace lists; they are reached through their experiment or evaluation.

## Connecting an agent

1. **API key.** An owner creates one under **Settings → API keys**. It goes in the agent's environment or secret manager as `AGENTLENS_API_KEY`, and in `.env.example` without a value. Never ask the user to paste it into the chat.
2. **Agent.** Created under **Settings → Agents**, or with `save_agent` over MCP once the user confirms. Note its slug: **Settings → Agents** lists it in the **Identifier** column, with a copy button. Turn on **Multi-turn conversations** and **Multi-tenant** when they apply.
3. **SDK.** Follow [Integration](references/integration.md).

Until an agent's first trace arrives, its **Overview** shows a connect card with the slug to use (**Connect Support Bot** for Support Bot), and **Docs → Send traces**, in the account menu, walks a person through the same setup.

## Sections

- [Integration](references/integration.md): adding the SDK to a Mastra, LangChain/LangGraph, pi, Claude Code (Claude Agent SDK) or OpenTelemetry agent, and checking its traces in AgentLens.
- [Versions](references/versions.md): running the agent on the version AgentLens holds (its model, instructions and skills), stamping each trace with it, and making new versions.
- [Knowledge](references/knowledge.md): pulling the agent's knowledge files into a snapshot, a folder or a prompt, and updating it over MCP: what belongs in it, how to write it, agreeing on each rule with the user, working in a draft, publishing and proving the change.
- [Scores](references/scores.md): user feedback and automated checks on traces.
- [Reviews](references/reviews.md): reading what reviewers said and fixing the agent, and writing the criteria they grade by.
- [Agent description](references/agent-description.md): writing, from the agent's code, how it works for the people who review it.
- [Tasks](references/tasks.md): adding traces that try no task to the agent's tasks.
- [Experiments](references/experiments.md): trying a change to the agent against the project's local dataset and comparing it with the run before.
- [Studio](references/studio.md): running AgentLens Studio on the developer's machine, pointing the agent and its experiments at it, its MCP server, and pulling, pushing, sending traces and resetting.
- [Evaluations](references/evaluations.md): building the agent's evaluation harness, running a version on the Dataset, judging the results the harness left undecided.
- [Privacy](references/privacy.md): masking data, deleting a user's or tenant's traces, retention.
- [Agent UI](references/agent-ui.md): building or improving the view AgentLens renders an agent's traces with, for the reviewer who judges them and from samples of its real traces, and pushing it.

## Environment variables

| Variable | |
| --- | --- |
| `AGENTLENS_API_KEY` | Required. Without it the SDK sends nothing and logs a warning, and pulling a version or knowledge throws. |
| `AGENTLENS_BASE_URL` | The AgentLens web app's address. Defaults to `https://agentlens.tech` (releases before 0.10.0 default to `https://agentlens.linnify.com`, which still works); set it only for another AgentLens, such as a local one (`http://localhost:3000`) or AgentLens Studio (`http://127.0.0.1:4100`, [Studio](references/studio.md)). The SDK adds `/api/v1` itself, so never end it in `/api` or `/v1`. The old api address, `https://api.agentlens.linnify.com`, answers only for releases before 0.9.0: remove it wherever a project still sets it. |
| `AGENTLENS_ENABLED` | `false`, `0`, `no` or `off` turns tracing off without a warning: tests, CI, local runs. Pulling versions and knowledge still works. |
| `AGENTLENS_ENVIRONMENT` | The traces' environment, read by the Mastra, LangChain, pi and Claude Code packages. |

## SDK rules

- Install the latest release and keep every `@linnify/agentlens-*` package on the same version: they are released together. Releases before 0.9.0 still deliver traces and scores, through the old api address, but have no experiments or evaluations: upgrade a project that pins one.
- For an option this skill doesn't show, read the package's README for its current release: `https://unpkg.com/@linnify/agentlens-<package>/README.md`.
- A change is done when its trace or score shows up in AgentLens, not when it compiles.

## AgentLens MCP server

AgentLens serves an MCP server at `https://agentlens.tech/api/mcp` (Streamable HTTP). It signs the user in with OAuth, and you then act as that user: you see the agents they can open, with their role on each. When it isn't connected, offer to connect it. For Claude Code:

```bash
claude mcp add --transport http --scope user agentlens https://agentlens.tech/api/mcp
```

When `agentlens` is connected at the former address, `https://agentlens.linnify.com/api/mcp`, its sign-in fails: remove it (`claude mcp remove agentlens --scope user`) and add it again with the address above.

The user then runs `/mcp`, picks `agentlens` and chooses **Authenticate**. When their browser is on another machine than Claude Code, `claude mcp login agentlens --no-browser` prints the sign-in link and takes the redirect URL back. Other clients add the same URL as a remote HTTP server.

When sign-in stops at `400 invalid_client_metadata` with "client_name must not contain AgentLens", the MCP client registered itself under a name with AgentLens in it. AgentLens refuses that name however it is spelled or spaced: set the client's name to that of its own application and connect again. Claude Code and Cursor register under their own names.

A tool refuses what the user's role cannot do in the web app, with the role it needs:

| Role | Can |
| --- | --- |
| Reviewer | Read their own reviews (and the others of a trace once they submitted theirs) and the agent's description |
| Builder | Everything a Reviewer can, plus every review, traces, tasks, the review criteria, the agent's description, the Dataset, versions, knowledge, evaluations, experiments and the agent's UI. AgentLens Studio needs this role on an agent to pull it |
| Owner | Everything a Builder can, plus deciding evaluation results or requesting a review of them, moving Dataset items, setting the review criteria and agent type, and an agent's slug, retention and harness URL |

Every tool but the first two takes the agent's slug as `agent`.

| Tools | For |
| --- | --- |
| `list_agents`, `list_organizations`, `get_agent` | The agents the user can open with their slugs, settings and members (their emails filter reviews by reviewer) |
| `list_traces` | An agent's traces, newest first, each with the `version` it ran and `failedSteps` (the steps where an error started, without the steps it passed up through or a guardrail's block), filtered by date, `name`, `sessionId`, `userId`, `environment`, `tenant`, `status` (`completed`, `blocked`, `failed`, `running`, `unfinished`; `blocked` is a run a guardrail stopped before it answered), `task` (an id, or `"none"`), `version` (a version's name) or a score; each also has its `reviews` (status and reviewer) and the owner's `decision` |
| `get_trace`, `get_observation`, `search_trace` | One trace with its version, task, scores, reviews and decision, and its steps as an outline numbered `#1`, `#2`…, without the framework's own spans (`view: "all"` lists them too); one step's full payload by its `#ref`; where a text appears across every step |
| `list_reviews`, `get_review` | [Reviews](references/reviews.md): reviews by `status` (`REQUESTED`, `IN_PROGRESS`, `SUBMITTED`), `reviewer` (an email, or `"unassigned"`) and `decision`, each with its trace's `version`, `reviewer`, `requestedBy`, `requestedAt`, `submittedAt` and, for owners and builders, `decision`; one review, by its id or its trace's id, with its grades, comment threads, the trace's other reviews and every reviewer's text on a failed grade (`shouldHave`). A reviewer gets only their own |
| `list_tasks`, `set_trace_task` | [Tasks](references/tasks.md) |
| `get_review_criteria`, `save_criterion`, `delete_criterion`, `set_agent_type` | [Reviews](references/reviews.md#the-criteria-reviewers-grade): the agent type and the criteria reviewers grade on every review, with the guidance they grade by; create, update or delete a criterion, set the type |
| `get_agent_guide`, `save_agent_guide` | [Agent description](references/agent-description.md): how the agent works, as its reviewers read it |
| `create_experiment`, `update_experiment`, `list_experiments`, `get_experiment`, `list_experiment_items`, `compare_experiments`, `delete_experiment` | [Experiments](references/experiments.md) |
| `list_versions`, `get_version`, `create_version`, `add_label`, `remove_label`, `get_instructions`, `create_instructions_version`, `list_skills`, `get_skill`, `create_skill_version` | [Versions](references/versions.md#making-a-version): the agent's versions as the SDK pulls them, their numbered instructions and skills, and labels other than `production`. The two create tools answer `status: "created"` with the new number, or `status: "unchanged"` with the latest number when nothing changed |
| `list_knowledge`, `get_knowledge`, `create_knowledge_version`, `edit_knowledge` | [Knowledge](references/knowledge.md#reading-and-changing-it): the agent's knowledge areas with their numbers and files; save a whole area, or only the files that change, as its next number |
| `pull_knowledge`, `push_knowledge_draft`, `get_knowledge_draft`, `save_knowledge_draft`, `publish_knowledge_draft`, `discard_knowledge_draft` | [Knowledge in a draft](references/knowledge.md#changing-an-area-in-a-draft): copy an area to a local folder, change its files, save the folder as the area's draft, and publish it as the next number |
| `pull_agent`, `import_traces` | [Studio](references/studio.md): what AgentLens Studio calls to copy an agent (every version, instructions and skill with its files, in one call; of its knowledge, only the numbers each version takes) and to send its traces (up to 20 per call, each answering `created`, `updated`, `reviewed` or `not_live` with its URL; `environment` is `local` when a trace has none) |
| `list_dataset_items`, `get_dataset_item`, `list_evaluations`, `get_evaluation`, `get_evaluation_result`, `compare_evaluations`, `start_evaluation`, `cancel_evaluation`, `decide_evaluation_result`, `request_evaluation_result_review`, `approve_dataset_item`, `reopen_dataset_item`, `drop_dataset_items` | [Evaluations](references/evaluations.md) |
| `save_agent` | Creates or updates an agent, including its harness URL |
| `list_agent_ui_versions`, `activate_agent_ui` | [Agent UI](references/agent-ui.md): the pushed versions of an agent's UI; which one is active, or none |

Tools that write change what the whole team sees. Confirm with the user before `save_agent` (a new slug sends new traces elsewhere), `start_evaluation`, `cancel_evaluation`, `create_instructions_version`, `create_skill_version`, `create_knowledge_version`, `edit_knowledge`, `publish_knowledge_draft`, `discard_knowledge_draft`, `create_version`, `add_label`, `remove_label`, `decide_evaluation_result`, `request_evaluation_result_review`, the three Dataset item tools, `delete_experiment`, `import_traces`, `activate_agent_ui`, `save_criterion`, `delete_criterion`, `set_agent_type` and `save_agent_guide`. `push_knowledge_draft`, `save_knowledge_draft`, `create_experiment`, `update_experiment` and `set_trace_task` are part of the work that uses them.

Without the MCP server, AgentLens returns an agent's latest traces with the API key:

```bash
curl -s -H "Authorization: Bearer $AGENTLENS_API_KEY" \
  "${AGENTLENS_BASE_URL:-https://agentlens.tech}/api/v1/agents/<slug>/traces?limit=5"
```

## Pushing agent UIs from CI

An [agent's UI](references/agent-ui.md) is pushed from the team's main branch, so every version records the repository, commit and branch it came from. Add the organization's API key to the repository as the `AGENTLENS_API_KEY` secret, and a workflow:

```yaml
name: Agent UI

on:
  push:
    branches: [main]
    paths: ['agentlens/**', 'package.json', 'package-lock.json']

jobs:
  push:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npx agentlens ui push
        env:
          AGENTLENS_API_KEY: ${{ secrets.AGENTLENS_API_KEY }}
```

Use the repository's own main branch, package manager and lockfile. When `agentlens/` is its own package (`init --package`), set `working-directory: agentlens` on the install and push steps, and keep only `agentlens/**` in `paths`. Pushing an unchanged UI creates nothing.
