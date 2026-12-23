# Integration

Install the package for the agent's framework, give it the agent's slug, set the trace fields that apply, then run the agent and check the trace in AgentLens. If the project already sends traces to another tool or has its own OpenTelemetry setup, keep it: AgentLens runs next to it.

| Agent built with | Package |
| --- | --- |
| Mastra | `@linnify/agentlens-mastra` |
| LangChain or LangGraph: `createAgent`, `StateGraph`, plain models, chains, tools | `@linnify/agentlens-langchain` |
| pi | `@linnify/agentlens-pi` |
| Claude Code, driven with `query()` from the Claude Agent SDK | `@linnify/agentlens-claude` |
| Any other Node.js code | `@linnify/agentlens-otel` |

## Mastra

```ts
import { AgentLensExporter } from '@linnify/agentlens-mastra';

export const agentLensExporter = new AgentLensExporter({ agent: 'support_bot' });

new Mastra({
  observability: new Observability({
    configs: { default: { serviceName: 'support-bot', exporters: [agentLensExporter] } },
  }),
});
```

- The Mastra thread becomes the trace's session and the Mastra resource its user.
- Per run, `tracingOptions: { metadata: { tenant, userId, sessionId, environment } }`. For a tenant kept on the request context, add `requestContextKeys: ['tenant']` to the config.
- `agentlensAgent` in the same metadata sends that run to another agent.
- Mastra scorer results and `addFeedback()` calls arrive as scores on their trace.

## LangChain and LangGraph

```ts
import { AgentLensCallbackHandler } from '@linnify/agentlens-langchain';

export const agentLens = new AgentLensCallbackHandler({ agent: 'support_bot' });

await agent.invoke(input, {
  callbacks: [agentLens],
  configurable: { thread_id: conversationId },
  metadata: { userId, tenant },
});
```

- `thread_id` becomes the session. Run `metadata` sets `userId`, `tenant`, `sessionId`, `environment` and `agentlensAgent`, and wins over the handler's options.
- The `mask` option runs on every input, output and metadata value before it is sent: use it to strip secrets from graph state.
- When the app does its own steps around the agent, or a tool calls a model with its own callbacks, start the trace yourself: `const root = agentLens.startObservation('support', { input, userId, sessionId }, { asType: 'agent' })`, run the agent inside `root.run(() => …)`, and call `root.end({ output })` last.
- Scripts, serverless functions and tests: `await awaitAllCallbacks()` (from `@langchain/core/callbacks/promises`), then `await agentLens.shutdown()`.

## pi

```bash
pi install npm:@linnify/agentlens-pi
export AGENTLENS_API_KEY=... AGENTLENS_AGENT=builder
```

Each prompt becomes a trace and pi's session its session. `AGENTLENS_USER_ID`, `AGENTLENS_TENANT`, `AGENTLENS_ENVIRONMENT`, `AGENTLENS_SESSION_ID` and `AGENTLENS_METADATA` (a JSON object) set the rest. An app that spawns pi and wants to score the result sets `AGENTLENS_TRACE_ID` to 32 hex characters first.

## Claude Code

For an app that runs Claude Code with `query()` from `@anthropic-ai/claude-agent-sdk` (0.3.274 or newer):

```ts
import { query } from '@anthropic-ai/claude-agent-sdk';
import { AgentLensClaude } from '@linnify/agentlens-claude';

const agentLens = new AgentLensClaude({ agent: 'factory', mcpServers: ['factory'] });

const run = agentLens.startRun({ prompt, userId, tenant });
let error: unknown;
try {
  const options = await agentLens.options({ model: 'claude-haiku-5-5', cwd: '/work/repo' });
  for await (const message of query({ prompt, options })) run.observe(message);
} catch (caught) {
  error = caught;
} finally {
  await run.end({ error });
}

await agentLens.shutdown(); // once, before the process exits
```

- Pass all of the app's `query()` options through `agentLens.options()`, `env` included. It makes Claude Code report its model calls to this process; an `env` set afterwards drops that, and the trace loses the system prompt, the cost and the output tokens.
- Give `run.observe()` every message, in order, before the app filters them.
- `startRun()` takes `agent`, `sessionId`, `userId`, `tenant`, `environment`, `version`, `experimentId`, `evaluationId`, `metadata` and `traceId` for one run. Claude Code's session is the trace's session unless you set one.
- `mcpServers` names the app's own MCP servers: their tools show as `create_pull_request` instead of `mcp__factory__create_pull_request`.
- One `startRun()` per prompt. With streaming input, call `options()` once, end a run at its `result` message and start the next.
- When the app stops a run itself, call `run.end({ stopped: true })`.
- On a Claude subscription the cost is what the tokens would cost on the API, not what is billed.
- The prompt is traced as Claude Code sent it, with the contents of `CLAUDE.md` files and the signed-in account's email address: see [Privacy](privacy.md).

## OpenTelemetry

```ts
import { AgentLensSpanProcessor } from '@linnify/agentlens-otel';
import { NodeTracerProvider } from '@opentelemetry/sdk-trace-node';

const provider = new NodeTracerProvider({
  spanProcessors: [new AgentLensSpanProcessor({ agent: 'support_bot' })],
});
provider.register();
```

Every span the provider starts is sent. AgentLens reads only the `agentlens.*` attributes, so spans from auto-instrumentation (HTTP servers, the Vercel AI SDK) arrive without input, output, model or usage. Set them with `AGENTLENS_ATTRIBUTES`, JSON values as strings:

| Attribute | On | Value |
| --- | --- | --- |
| `OBSERVATION_TYPE` | every span | `'agent'`, `'generation'`, `'tool'` or `'span'`. Make each run's root span `'agent'`: AgentLens counts only traces that start with an agent step as runs |
| `OBSERVATION_INPUT`, `OBSERVATION_OUTPUT` | every span | JSON |
| `OBSERVATION_MODEL` | generations | the model id, as the provider reports it |
| `OBSERVATION_MODEL_PARAMETERS` | generations | JSON, e.g. `{ "temperature": 0.2 }` |
| `OBSERVATION_USAGE` | generations | `{ "input", "output", "total", "cache_read", "cache_write" }` tokens; `input` includes the cached ones |
| `OBSERVATION_COST` | generations | `{ "input", "output", "total" }` in USD. Leave it out and AgentLens prices known models from the usage |
| `OBSERVATION_METADATA` | any span | a JSON object |
| `TRACE_USER_ID`, `TRACE_SESSION_ID`, `TRACE_TENANT`, `TRACE_ENVIRONMENT` | the root span | strings |
| `TRACE_VERSION` | every span; `withVersion()` sets it | the name of the [version](versions.md) that ran, e.g. `v1.5` |

- A span ended with `SpanStatusCode.ERROR` marks that step as failed, with its message. The trace fails only when its root span ends that way; a failed step inside a run that finished counts in its failed steps.
- To send a trace to another agent, start its root span inside `withAgent('billing_bot', () => tracer.startActiveSpan(…))`. A root started outside it, such as an HTTP server span, keeps the default agent and the trace splits in two.
- Short-lived processes: `await provider.forceFlush()` before exiting.

## Running on a version AgentLens holds

An agent can pull its model, instructions and skills from AgentLens when it runs, instead of keeping them in the repository, and each trace then carries the name of the version that ran it: [Versions](versions.md).

## Runs of an experiment or an evaluation

A run started by a dataset script or an evaluation harness carries the id of its experiment or evaluation, which keeps its trace out of the normal lists and with its run. How each package takes that id is in [Experiments](experiments.md) and [Evaluations](evaluations.md).

## What reviewers read

The trace's input and output come from its root. Make them the user's message and the agent's answer, not the request object or the whole graph state. A list of `{ role, content }` messages, with tool calls, shows as a conversation; any other value shows as JSON. The Mastra, LangChain and Claude Code packages do this already.

## Check it in AgentLens

1. Run the agent once, end to end.
2. Find the trace: `list_traces` with the agent's slug, then `get_trace` (or the `curl` in SKILL.md).
3. Check that:
   - the input is the user's message and the output the agent's answer;
   - each model call is a generation with its model, tokens and cost, each tool call a tool, each sub-agent an agent;
   - session, user, tenant and environment are set wherever the code has them;
   - no secret or unneeded personal data is in any input, output or metadata;
   - a failed run shows as failed.
4. Fix what's off and run it again. Report the trace id.

When no trace arrives, read the app's logs:

| Log | Fix |
| --- | --- |
| `[AgentLens] Missing API key; traces will not be sent` | Load `AGENTLENS_API_KEY` before the SDK is constructed |
| `[AgentLens] Sending N span(s) failed: HTTP 401` | The key is wrong or was deleted |
| `[AgentLens] https://api.agentlens.linnify.com no longer accepts traces; sending to https://agentlens.tech instead` (`https://agentlens.linnify.com` before 0.10.0) | Remove the old address from `AGENTLENS_BASE_URL`, or set it to `https://agentlens.tech` |
| `[AgentLens] The base URL … ends in /v1` (or `/api`) | Set `AGENTLENS_BASE_URL` to the web app's address alone; the SDK adds `/api/v1` |
| `[AgentLens] Sending N span(s) failed: HTTP 404 (… is not an AgentLens endpoint …)` or `HTTP 301 (AgentLens answered with a redirect …)` | `AGENTLENS_BASE_URL` is not the AgentLens web app's address (an old api address or port, or `http://` for an `https://` host) |
| `[AgentLens] Span "…" has no agent and was dropped` | Pass `agent` to the SDK, or set it per trace |
| `[AgentLens] N span(s) were rejected: …` | The slug doesn't match an agent of the organization, or the trace names an experiment or evaluation that isn't that agent's |
| Nothing | `AGENTLENS_ENABLED` is off, or the process exited before flushing |
