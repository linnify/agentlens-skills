# Experiments

An experiment is one run of the project's own dataset against a change to the agent: other instructions, skills or model, as an [experiment version](#experiment-versions), or a change to the agent's code. A local script runs every case through the agent and records it as an **item** of the experiment, with its input, context, expected answer, trace and scores. AgentLens then shows the run's aggregates and compares it with the run before.

The dataset, the script and the grading belong to the project. AgentLens stores the runs. An experiment is created over MCP (`create_experiment`) or by the script (`client.experiments.create()`), and its tools need the Builder role. To keep the runs on the developer's machine, point the script and the agent at [AgentLens Studio](studio.md): the same code and tools work there, and nothing reaches AgentLens.

## Recording a run

The script takes an experiment id and wraps each case:

```ts
import { AgentLensClient } from '@linnify/agentlens-client';
import { createTraceId } from '@linnify/agentlens-mastra';

const client = new AgentLensClient({ agent: 'support_bot' });
const experiment = client.experiment(process.env.AGENTLENS_EXPERIMENT_ID!);

for (const testCase of dataset) {
  const traceId = createTraceId();
  const item = experiment.item({
    key: testCase.id,
    input: testCase.question,
    context: { plan: testCase.plan },
    expected: testCase.answer,
    traceId,
  });
  try {
    const result = await agent.generate(testCase.question, {
      tracingOptions: { traceId, metadata: { ...experiment.metadata } },
    });
    item.score({ name: 'Case passed', value: grade(testCase, result) });
  } catch (error) {
    item.fail(error);
  }
}

await client.shutdown(); // sends the items, then the scores
```

| | |
| --- | --- |
| `key` | Identifies the case across experiments, so the same case pairs up in a comparison. Use the dataset row's id. It defaults to a hash of the input |
| `trial` | An integer from 1, default 1. Repeat a case with trials 1, 2, 3 to see how often it passes |
| `input` | Required, any JSON value |
| `context` | An object of key/value pairs the case ran with: tenant, plan, the signed-in customer |
| `expected` | What a good answer is, any JSON value |
| `traceId` | The trace this run will have, always a new one. When the framework picks it, leave it out and call `item.setTrace(traceId)` after the run |

- `item.fail(error)` records a run that threw. `item.score()` takes the same values as `score.create()` ([Scores](scores.md)) and needs the item's trace.
- Give every case one BOOLEAN score that says whether it passed. A comparison counts a case as fixed or regressed only when a BOOLEAN score flips or a run starts or stops failing.
- The Mastra and LangChain packages' `client` has the same `experiment()`.

The run's trace must carry the experiment's id, or it shows up among the live traces:

| Integration | How the trace gets the experiment id | The trace id |
| --- | --- | --- |
| Mastra | `tracingOptions.metadata: { ...experiment.metadata }`; with `AgentLensVersions`, the request context instead (below) | `createTraceId()` passed as `tracingOptions.traceId`, or `result.traceId` |
| LangChain | Run `metadata: { ...experiment.metadata }`, or the handler's `experimentId` option | Pass your own `runId` (a UUID); the trace is `traceIdFromRunId(runId)` |
| OpenTelemetry | Run it inside `withExperiment(experimentId, () => …)` | `rootSpan.spanContext().traceId` |
| pi | `AGENTLENS_EXPERIMENT_ID` in pi's environment | `AGENTLENS_TRACE_ID`, 32 hex characters, set before spawning pi |
| Claude Code | `startRun({ experimentId })` | `run.traceId`, or `createTraceId()` from `@linnify/agentlens-otel` passed as `startRun({ traceId })` |

## Experiment versions

An agent that pulls its versions from AgentLens ([Versions](versions.md)) tries other instructions, skills or model as an **experiment version**: a version made for one experiment, from code or over MCP, with nothing kept in local files. Its new instructions and skill files are drafts, with no number, shown only on the experiment's page; **Save as version** there turns the experiment version into a real one.

```ts
const created = await client.experiments.create({
  name: 'Shorter refund replies',
  version: {
    from: { label: 'production' },
    instructions: 'You are Support Bot for {{company}}. Answer refund questions in two sentences.',
    skills: [{ name: 'handover' }, { files: [{ path: 'SKILL.md', content: refundPolicySkill }] }],
  },
});

const experiment = client.experiment(created.id);
```

- `version` is `{ name }` to run an existing version as it is, or an experiment version: `from` (`{ name }` or `{ label }`) copies that version's model, instructions and skills, and `model`, `instructions` and `skills` each replace what it gave. Without `from`, `model` and `instructions` are required. The knowledge is the one of `from`, at the same numbers; to try other knowledge, make a version with it and run that version.
- `model` is `{ id, provider?, effort?, maxOutputTokens?, temperature?, topP?, params? }` and replaces the whole model, so send every setting to keep. AgentLens works out the provider from the id when it is left out.
- `skills` replaces the whole list. A skill is `{ name }`, the latest number of a skill the agent has, or `{ files }`, a draft: its `SKILL.md`, which names it, and the other files, each `{ path, content, encoding? }` with `encoding` `utf8` (default) or `base64`. Instructions or files identical to a numbered version reuse that number.
- `create()` is sent once, never retried, since a retry could make a second experiment, and resolves to `{ id, name, agent, version }`. `client.experiment(id).version()` pulls the version again, in another process too.
- **Run each case on it.** With Mastra's `AgentLensVersions`, put `experiment.metadata` in the request context, `requestContext: new RequestContext(Object.entries(experiment.metadata))`: the agent runs the experiment's version and the trace carries the experiment's id. Otherwise build the agent from `await experiment.version()`. Either way the traces carry no version name, since an experiment version has none.
- **Over MCP**, `create_experiment` takes the same `version`, and `get_experiment` returns the version an experiment runs, where a `null` number marks a draft.
- **On the experiment's page**, the **Version** tab shows what it ran: **Unsaved** until it is saved, each new instructions or skill file marked **Draft**. **Save as version** there, the user's call, names it (the next `v1.x`), numbers its drafts and adds it to **Versions**, with no label.

## Trying a change

1. **Baseline.** `list_experiments` for the agent. Use the latest run of the unchanged agent as the baseline. If there is none, or the dataset changed since, run one first: step 3 with nothing changed.
2. **Make the change:** as an experiment version for the instructions, skills or model of an agent that pulls its versions from AgentLens, in the repository for anything else.
3. **Create the experiment.** `create_experiment` with a `name` that says what changed ("effort medium"), a `description`, `metadata` with the values that define the run (`{ "model": "…", "effort": "medium", "instructions": "<commit or hash>" }`), and the experiment version as `version`. It returns the id.
4. **Run the project's script with that id** and wait for it to finish. When the agent pulls its versions, the process that runs the agent (a server, not only the script) needs the same `AGENTLENS_BASE_URL`, since it pulls the experiment's version.
5. **Read it.** `get_experiment` for the pass rate, each score's aggregate, failed runs, latency, tokens and cost.
6. **Compare.** `compare_experiments` with `baseline` and `candidate`: the cases that were fixed, regressed, mixed (one score better, another worse) or changed, and the score, latency and cost differences. For each regressed case, `list_experiment_items` with its `key` gives the trace id, and `get_trace` shows why. The experiment's page shows the same comparison in its **Compare** view, next to **Runs**: each case marked **Worse**, **Mixed**, **Better**, **Changed**, **New**, **Missing** or **Same**, against the baseline picked there (`?view=compare&baseline=<experiment id>`). Point the user to it.
7. **Report** the change, the pass rate before and after, the fixed and regressed cases with their trace ids, and the cost and latency difference. A change that fixes three cases and breaks two is the user's call. One they keep is saved with **Save as version** on the experiment's page, or committed when it is code.

A model does not answer the same way twice. Before calling a case fixed or regressed on one run, repeat it with several trials and compare how often it passes.

`delete_experiment` removes an experiment with its items and traces: only when the user asks.

## Check it in AgentLens

After a run, `get_experiment` shows as many items as the dataset has cases (times the trials), each with a trace, and the **Experiments** list's **Version** column shows what it ran: a version's name, **Unsaved** for an experiment version not saved yet, and nothing for a change in the code; `list_experiment_items` with `failed: true` lists the runs that threw. `list_traces` for the agent shows none of the run's traces. An item AgentLens refuses (an experiment the organization doesn't have, a trace that already belongs to another item, a reviewed trace or a Dataset item's trace) is logged as `[AgentLens] Experiment item "<key>" (trial <n>) of experiment <id> was rejected: <reason>`.
