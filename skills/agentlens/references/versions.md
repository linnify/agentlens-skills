# Versions

A version is a setup of the agent that AgentLens holds: a model with its settings, one instructions version, and a set of skill versions and knowledge areas. The agent pulls a version when it runs, instead of keeping its prompt and skills in the repository, and each trace carries the name of the version that ran it. Evaluations run a version; an experiment can run a version of its own ([Experiments](experiments.md#experiment-versions)). People make versions on the **Versions**, **Instructions**, **Skills** and **Knowledge** pages, and you make them over MCP ([Making a version](#making-a-version)).

| Field | |
| --- | --- |
| `name` | `v1.5`; `null` for an experiment version |
| `labels` | A label points at one version. `production` is the version an agent runs when nothing else is named |
| `model` | `id`, `provider` (`anthropic`, `openai`, `google`, or `null`), `effort`, `maxOutputTokens`, `temperature`, `topP` (`null` when not set) and `params`, the additional parameters |
| `instructions` | `number`, `text`, `variables` (the names of its `{{variable}}` placeholders) and `compile(values)` |
| `skills` | Each skill's `name`, `number`, `description`, `instructions` (its `SKILL.md` without the frontmatter) and `files` (`{ path, encoding, content }`, `utf8` or `base64`) |
| `knowledge` | Each knowledge area's `name`, `number` and `description`, without the files: `client.knowledge.pull({ version })` pulls them ([Knowledge](knowledge.md)) |

An instructions, skill or knowledge number (`#14`) never changes: an edit is a new number. A draft of an experiment version has `number: null`.

## Pulling a version

```ts
import { AgentLensClient } from '@linnify/agentlens-client';

const client = new AgentLensClient({ agent: 'support_bot' });

const version = await client.versions.get();                  // the version labeled production
await client.versions.get({ label: 'staging' });
await client.versions.get({ name: 'v1.5' });

version.instructions.compile({ company: 'Acme' });             // the instructions, {{company}} filled
await version.skills.writeTo('.agentlens/skills');             // ['/app/.agentlens/skills/handover']
```

- **Pull on every request**, not once at start. Each name and label is cached for 60 seconds, then served from the cache at once and refreshed in the background, so a new version or a moved label reaches a running process without a restart, and only its first pull waits for AgentLens.
- **Let a failed pull fail the request.** A pull with no cached copy yet rejects: no API key, a name or label the agent doesn't have, or AgentLens unreachable after the retries. Never fall back to a prompt kept in the code: the trace would name a version that didn't run. When a refresh fails, the last good copy keeps being served, with a warning.
- **Fill every placeholder.** `compile()` leaves a `{{name}}` it got no value for as written. `version.instructions.variables` lists the names.
- **Skills as content or as folders.** A framework that takes a skill's text uses `version.skills`. One that reads skills from disk takes the folders `version.skills.writeTo(dir)` returns: it writes each skill to `<dir>/<skill name>/` with its files decoded, replacing that folder only. Write them to a gitignored folder: the skills live in AgentLens.
- `AGENTLENS_ENABLED=false` turns tracing off, not pulling.

## Mastra

`AgentLensVersions` from `@linnify/agentlens-mastra` gives the agent's parts as resolvers of the version each request names, and stamps the version on the trace:

```ts
import { Agent } from '@mastra/core/agent';
import { AgentLensVersions } from '@linnify/agentlens-mastra';

const versions = new AgentLensVersions({ agent: 'support_bot' });

export const supportBot = new Agent({
  id: 'support_bot',
  name: 'Support Bot',
  instructions: versions.instructions({ company: 'Acme' }),
  model: versions.model(),
  defaultOptions: versions.defaultOptions({ maxSteps: 10 }),
  skills: versions.skills(),
  tools,
});
```

A request names its version in its request context; the first key set wins:

| Request context key | The request runs |
| --- | --- |
| `agentlensVersion` | The version with that name, e.g. `v1.5` |
| `agentlensLabel` | The version holding that label, e.g. `staging` |
| `agentlensExperimentId` | The experiment's version |
| none | The version labeled `production`, or the `label` option's |

- An agent with a `requestContextSchema` declares the three keys as optional strings.
- **`defaultOptions()` stamps the trace**, as tracing metadata: `agentlensVersion` (the name, even when the request named a label) and the request context's `agentlensExperimentId` and `agentlensEvaluationId`. It also sends the model settings: effort as `effort` for `anthropic`, `reasoningEffort` for `openai` and `thinkingConfig.thinkingLevel` for `google` (Vertex AI reads it too). Without `defaultOptions()` the trace carries no version.
- `model()` gives Mastra's model router id (`google/gemini-3.5-flash`), which reads the provider's usual API key variable. To build the model yourself, pass a function: `versions.model(({ id }) => vertex(id))`.
- `skills()` gives inline skills: each `SKILL.md` and the text files under `references/`, with a warning naming any other file. `skills({ dir: '.agentlens/skills' })` writes every file to disk instead.
- `instructions()` takes the placeholders' values as an object, or a function of `{ version, requestContext }`. For a prompt it can't build, such as a section added per conversation, use the request's version:

```ts
instructions: async ({ requestContext }) => {
  const version = await versions.get({ requestContext });
  return `${version.instructions.compile({ company: 'Acme' })}\n\n${conversationContext(requestContext)}`;
},
```

Every resolver of a request uses the same version, pulled once per request context, even if a label moves while it runs.

## LangChain, pi, Claude Code and OpenTelemetry

Pull the version with the client, build the agent from it, and send its name with the run:

| Integration | The version on the trace |
| --- | --- |
| LangChain | `metadata: { agentlensVersion: version.name }` on the run, or the handler's `version` option for a handler that always runs one version |
| OpenTelemetry | Start the root span inside `withVersion(version.name, () => …)` |
| pi | `AGENTLENS_VERSION` in the environment pi runs with; the model, effort, instructions and skill folders go to pi's `--model`, `--thinking`, `--append-system-prompt` and `--skill` flags |
| Claude Code | `startRun({ version: version.name })`; the model, effort and instructions go to `query()`'s `model`, `effort` and `systemPrompt` options, and the skill folders to a local plugin in `plugins` |

Send the resolved `version.name`, never the label. An experiment version has no name, so its traces carry none and show with their experiment.

## Making a version

A version is made in AgentLens, not in the repository: its instructions, skills and knowledge first, then the version that picks them. Each tool needs the Builder role, and each one that writes is the user's call.

| In the web app | Over MCP |
| --- | --- |
| **Instructions** → **New instructions version** | `create_instructions_version` with the full `text` and a `note` on what changed (required after #1). It answers `status: "created"` with the new number; text the same as the latest number saves nothing and answers `status: "unchanged"` with that number |
| **Skills** → **New skill** uploads a `SKILL.md` or a zipped skill folder; a skill's page has **Upload #N** for its next number and **Download #N** as a zip | `create_skill_version` with the folder's `files` (`{ path, content, encoding? }`, `SKILL.md` at its root with `name` and `description` in its frontmatter) and a `note`. It answers `status: "created"` with the new number, or `status: "unchanged"` with the latest number when the files are the same |
| **Knowledge** → **New area**, or **Start from #N** on an area | `create_knowledge_version`, `edit_knowledge`, or a draft and `publish_knowledge_draft` ([Knowledge](knowledge.md#reading-and-changing-it)) |
| **Versions** → **New version**, in three steps: **Model**, **Instructions, skills and knowledge** (it takes the latest instructions; tick the skills and knowledge areas), **Name**; then **Create version**, or **Create and evaluate** to open New evaluation on it | `create_version` with `name`, `description`, `model` (`{ id, effort?, maxOutputTokens?, temperature?, topP?, params? }`, the provider worked out from the id) and `skills` and `knowledge` (their names). It takes the latest instructions, and each skill's and area's latest number |
| A version's page: **Promote to production**, **Add label**, and under its ⋯ button **New version from v1.5** and **Delete version** | `add_label` and `remove_label`, for any label but `production` |

- **From AgentLens Studio**, a version made and measured locally reaches AgentLens with **Push**: its new instructions and skills become the next numbers, and the version arrives without a label ([Studio](studio.md#pull-push-send-and-reset)).
- **`production` moves only through Promote to production** in the web app: `add_label` and `remove_label` refuse it. A new version has no label, so it runs only where a request names it until a person promotes it: give the user its page.
- A version never changes after it is created, except its description. New instructions, skill files or knowledge reach the agent only through a new version.
- Read before you write: `list_versions` (each version's model, instructions, skill and knowledge numbers, labels, trace count and latest evaluation), `get_version` (by `name` or `label`, production by default, as the SDK pulls it; `includeFiles` adds the skills' contents), `get_instructions` and `get_skill` (the latest number, or the `number` you pass, with the versions using it) and `list_skills`.

### Moving an agent onto versions

An agent that keeps its prompt and skills in the repository gets its first version from them:

1. `create_instructions_version` with the prompt as it is, each value the code fills in at run time written as a `{{placeholder}}`.
2. `create_skill_version` with each skill folder.
3. `create_version` named `v1.0` with the model and effort the code uses, and those skills.
4. Ask the user to promote it: **Versions** → `v1.0` → **Promote to production**.
5. Switch the code to pull it ([Pulling a version](#pulling-a-version)), run it once and check the trace shows `v1.0`. Then remove the prompt and skill files from the repository.

## Check it in AgentLens

1. Run the agent once naming no version, and once naming another one.
2. In **Traces**, the **Version** column (it appears once the agent's traces carry a version) shows the version each trace ran: the `production` version's, then the one named. A name with a dashed icon isn't one of the agent's versions. The **Version** filter (`?version=v1.5`) lists one version's traces, and a version's page links its count ("2 traces") there. Over MCP, `list_traces` takes the same `version` filter and every trace carries its `version`; `list_versions` gives each version's trace count.
3. When a run fails before the model is called, read the error:

| Error or log | Fix |
| --- | --- |
| `[AgentLens] Missing API key, so the version labeled production of support_bot can't be pulled. Set AGENTLENS_API_KEY.` | Load `AGENTLENS_API_KEY` before the first request |
| `[AgentLens] Pulling version v9 of support_bot failed: HTTP 404 Version v9 of support_bot not found` | The request names a version the agent doesn't have |
| `… HTTP 404 No version of support_bot has the label production` | The agent has no version in production yet: someone promotes one in AgentLens |
| `[AgentLens] Refreshing … failed: … Keeping version v1.5 of support_bot.` | AgentLens didn't answer; the cached version keeps running |
| `[AgentLens] The instructions of version v1.5 of support_bot use {{company}}, which got no value, …` | Pass that placeholder's value to `versions.instructions()` |
| `[AgentLens] version v1.5 of support_bot runs the model "…" with no provider, …` | Pass a function to `versions.model()` that builds the model |
