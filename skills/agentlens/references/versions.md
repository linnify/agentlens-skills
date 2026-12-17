# Versions

A version is a setup of the agent that AgentLens holds: a model with its settings, one instructions version and a set of skill versions. The agent pulls a version when it runs, instead of keeping its prompt and skills in the repository, and each trace carries the name of the version that ran it. Evaluations run a version; an experiment can run a version of its own ([Experiments](experiments.md#experiment-versions)).

| Field | |
| --- | --- |
| `name` | `v1.5`; `null` for an experiment version |
| `labels` | A label points at one version. `production` is the version an agent runs when nothing else is named |
| `model` | `id`, `provider` (`anthropic`, `openai`, `google`, or `null`), `effort`, `maxOutputTokens`, `temperature`, `topP` (`null` when not set) and `params`, the additional parameters |
| `instructions` | `number`, `text`, `variables` (the names of its `{{variable}}` placeholders) and `compile(values)` |
| `skills` | Each skill's `name`, `number`, `description`, `instructions` (its `SKILL.md` without the frontmatter) and `files` (`{ path, encoding, content }`, `utf8` or `base64`) |

An instructions or skill number (`#14`) never changes: an edit is a new number. A draft of an experiment version has `number: null`.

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

## LangChain, pi and OpenTelemetry

Pull the version with the client, build the agent from it, and send its name with the run:

| Integration | The version on the trace |
| --- | --- |
| LangChain | `metadata: { agentlensVersion: version.name }` on the run, or the handler's `version` option for a handler that always runs one version |
| OpenTelemetry | Start the root span inside `withVersion(version.name, () => …)` |
| pi | `AGENTLENS_VERSION` in the environment pi runs with; the model, effort, instructions and skill folders go to pi's `--model`, `--thinking`, `--append-system-prompt` and `--skill` flags |

Send the resolved `version.name`, never the label. An experiment version has no name, so its traces carry none and show with their experiment.

## Check it in AgentLens

1. Run the agent once naming no version, and once naming another one.
2. Each trace shows the name of the version that ran: the `production` version's, then the one named.
3. When a run fails before the model is called, read the error:

| Error or log | Fix |
| --- | --- |
| `[AgentLens] Missing API key, so the version labeled production of support_bot can't be pulled. Set AGENTLENS_API_KEY.` | Load `AGENTLENS_API_KEY` before the first request |
| `[AgentLens] Pulling version v9 of support_bot failed: HTTP 404 Version v9 of support_bot not found` | The request names a version the agent doesn't have |
| `… HTTP 404 No version of support_bot has the label production` | The agent has no version in production yet: someone promotes one in AgentLens |
| `[AgentLens] Refreshing … failed: … Keeping version v1.5 of support_bot.` | AgentLens didn't answer; the cached version keeps running |
| `[AgentLens] The instructions of version v1.5 of support_bot use {{company}}, which got no value, …` | Pass that placeholder's value to `versions.instructions()` |
| `[AgentLens] version v1.5 of support_bot runs the model "…" with no provider, …` | Pass a function to `versions.model()` that builds the model |
