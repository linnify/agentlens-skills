# Evaluations

An evaluation runs one version of the agent on its Dataset, the traces an owner decided after a review, to answer two questions:

| Dataset item | Its question | It passes when |
| --- | --- | --- |
| **Approved**: its output is the expected answer | Did the change break something that worked? | The new answer is the same as the expected one |
| **Open**: an owner marked its output Needs improvement | Did the change fix what the reviewers flagged? | The new answer fixes what the comments and failed criteria point at |

AgentLens does not run the agent. The project's **harness** does: a service or script that has the agent's code and pulls the version it evaluates from AgentLens. It claims the evaluation, runs every item, reports each result and may decide it. A result it leaves undecided is decided by a person, in AgentLens or through you. Evaluation tools need the Builder role; deciding a result and moving a Dataset item need the Owner role.

## Building the harness

Use the client from `@linnify/agentlens-client` (or the Mastra and LangChain packages' `client`):

```ts
import { AgentLensClient, EvaluationTakenError, parseEvaluationWebhook } from '@linnify/agentlens-client';
import { RequestContext } from '@mastra/core/request-context';

const client = new AgentLensClient();

export const runEvaluation = async (evaluationId: string) => {
  let run;
  try {
    run = await client.evaluation(evaluationId).start();
  } catch (error) {
    if (error instanceof EvaluationTakenError) return; // another harness has it, it already ran, or it was cancelled
    throw error;
  }

  try {
    await client.versions.get({ agent: run.agent, name: run.version });
  } catch (error) {
    await run.fail(error); // e.g. the version was deleted
    return;
  }

  for (const item of run.items) {
    const result = run.result(item);
    try {
      // supportBot is built with AgentLensVersions: run.metadata makes it run run.version
      const answer = await supportBot.generate(toMessages(item), {
        requestContext: new RequestContext(Object.entries(run.metadata)),
        tracingOptions: { traceId: result.traceId },
      });
      if (item.expected) {
        const same = await sameAnswer(item.expected.outputText, answer.text); // 'same', 'different' or 'unsure'
        result.score({ name: 'same_answer', value: same.verdict, comment: same.reason });
        if (same.verdict !== 'unsure') result.decide(same.verdict === 'same' ? 'PASSED' : 'FAILED');
      } else {
        const fixed = await feedbackAddressed(item.feedback, answer.text);
        result.score({ name: 'feedback_addressed', value: fixed.verdict, comment: fixed.reason });
      }
    } catch (error) {
      result.fail(error);
    }
  }

  await run.finish(); // sends the queued results and scores, then ends the run
};

app.post('/agentlens/evaluations', async (req, res) => {
  const { evaluationId } = parseEvaluationWebhook(req.body);
  res.sendStatus(202);
  void runEvaluation(evaluationId);
});
```

- **The webhook is an optional notice.** When the agent has a harness URL, AgentLens posts `{ type: 'evaluation.created', evaluationId, agent, version, items }` to it once. Answer `2xx` at once and run in the background. Its answer never changes the evaluation: with no URL, or when the post fails, the evaluation stays pending and the harness is started by hand with the id, so give the project a command for that (`pnpm run evaluate <evaluationId>`).
- **`start()` claims the evaluation** with the organization's API key. There is no webhook secret: a forged notice names an evaluation the claim refuses. One harness gets the claim; another gets `EvaluationTakenError`.
- **The version is in AgentLens.** `run.version` is its name. Pull it before the items, `client.versions.get({ agent: run.agent, name: run.version })`, and fail the run with `run.fail(error)` when the pull fails, so a deleted version fails once instead of on every item. Then run each item on it: a Mastra agent built with `AgentLensVersions` takes `run.metadata` as its request context; any other agent is built from the pulled version ([Versions](versions.md)). Never run whatever prompt is checked out.
- **Each item carries what the run needs:** `itemId`, `status` (`APPROVED` or `OPEN`), `task` (its name, or null), the `context` it ran in (`tenant`, `userId`, `sessionId`, `environment`, `metadata`), the conversation `history` before it, its `input` and `inputText`, and either `expected` (the approved `output`, `outputText` and the `tools` it called) or `feedback` (the reviewed `output`, the submitted reviews' `threads` and the `failedCriteria`, each with `solutions`: what every reviewer who failed it said is wrong, as `{ reviewer, text }`). It is frozen when the evaluation is created.
- **Run the item as the original ran:** the same tenant and user, the history replayed, on a new session, so that the first run's memory does not leak in.
- **The trace must carry the evaluation's id and the version's name.** `run.metadata` is `{ agentlensEvaluationId, agentlensVersion }`: put it in the request context of a Mastra agent built with `AgentLensVersions` (or in `tracingOptions.metadata` of one without), or in LangChain's run `metadata`; `withEvaluation(run.id, () => withVersion(run.version, () => …))` in OpenTelemetry; `AGENTLENS_EVALUATION_ID` and `AGENTLENS_VERSION` for pi; `startRun({ evaluationId: run.id, version: run.version })` for Claude Code. The result's report also marks its trace as the evaluation's, so the id on the spans is what keeps the trace out of the live traces when the report never arrives. `run.result(item)` fixes the trace id before the run; `result.setTrace(traceId)` moves it when the framework picks the id.
- **The run's trace is a new one.** Never pass `item.itemId`, `expected.traceId` or `feedback.traceId` as the run's trace id: AgentLens refuses a report, spans and scores that name a reviewed trace or a Dataset item's trace, with "A run cannot take a reviewed trace or a Dataset item's trace; use the trace id of the run itself".
- **Decide approved items only when the check is reliable.** Compare what matters, not the wording: the same facts, the same decision, the same actions (a ticket opened, a handover). Answers are free text and ids differ on every run, so an exact match fails everything. When the check is unsure, leave the result undecided.
- **Never decide an open item.** AgentLens refuses it: passing an open item lets an owner approve it, which makes that answer the expected one for every later evaluation. Give it a hint score instead.
- **The harness's decision is final.** Nobody can overturn it in AgentLens; a wrong one is answered with a new evaluation.
- `result.score()` scores the result's trace with `source: 'harness'`. `result.fail(error)` records an item that could not run: it counts as failed, with the error shown. An item the harness never reported fails the same way when the run finishes.
- **A cancelled evaluation takes nothing more.** A builder or owner cancels a pending or running evaluation with **Cancel evaluation**, on its page or in its row's actions on **Evaluations**, or with `cancel_evaluation` over MCP. From then on `POST /evaluations/{id}/start` answers `409` "This evaluation was cancelled" (the client throws `EvaluationTakenError`), every entry of a `POST /evaluation-results` report comes back `ok: false` with "This evaluation was cancelled", and `POST /evaluations/{id}/finish` with the claim answers `200` `{ "status": "CANCELLED" }`. The results reported before the cancel stay. A harness that calls the API itself stops running items at the first refused report. With client 0.14.0 or later, loop with `for await (const item of run)` instead of over `run.items`: it ends after the item in flight once the run learns of the cancel. Pass `run.signal` to the agent's call (`abortSignal` in Mastra's `generate()`) to stop that item too. `start()` rejects with `EvaluationCancelledError`, a subclass of `EvaluationTakenError`, so the `return` above covers it, and `run.finish()` and `run.fail()` resolve to `'CANCELLED'`, which is not an error. Client 0.13.0 has no sign of the cancel during the run: it keeps running the items and logs `[AgentLens] The evaluation result of item <id> was rejected: This evaluation was cancelled` for each, and `run.finish()` resolves to `'CANCELLED'`.
- **Report at least every 15 minutes.** Every result created, decided or failed is sent within seconds and counts as a report; scores do not. A run fails when nothing is reported for 15 minutes, for example one item that runs longer than that with no other result reported in the meantime, and later reports are refused.

Then set the harness's address on the agent: an owner sets it under the agent's **Settings → Harness** with **Edit harness**, or `save_agent` sets `harnessWebhookUrl` over MCP once the user confirms (`null` removes it).

## Running an evaluation

1. **Pick the version.** `list_versions` gives each version's name and latest evaluation. A change that isn't in a version yet becomes one first: [Making a version](versions.md#making-a-version).
2. **Start it.** `start_evaluation` with the `version` name runs every Approved and Open item; `items` limits it to the Dataset item ids you list. It returns the evaluation's id and `webhookError` when the notice did not reach the harness; start the harness by hand with the id then. In the web app, **New evaluation** (on **Evaluations** or a version's page, or **Create and evaluate** at the end of **New version**) picks the version and the items.
3. **Follow it.** `get_evaluation` with the `id`: `status` goes from `PENDING` (waiting for a harness) to `IN_PROGRESS`, then `DONE` or `FAILED`, or `CANCELLED` when someone stopped it, with `cancelledBy` (a cancelled evaluation never finishes); `reported` counts the results reported so far (a result is reported once it has an outcome, a trace or an error); `error` says why a run failed. An evaluation still `PENDING` with a `webhookError` never reached the harness: AgentLens shows it as **Could not start**, and it waits for the harness to be started by hand with its id.
   When the user asks to stop one, `cancel_evaluation` with the `id` cancels a `PENDING` or `IN_PROGRESS` evaluation, as **Cancel evaluation** does in the web app, and returns it as `get_evaluation` does: `CANCELLED`, with the user as `cancelledBy`. The results reported before stay, and the harness can report nothing more. A finished, failed or already cancelled evaluation is refused. A cancel can't be undone: to run the version again, start a new evaluation.
4. **Read the results.** The counts of passed, failed and undecided for approved and open items. `failed` counts only results decided as failed, which includes an item the harness could not run; a result nobody has decided is undecided, never failed. A failed approved item is a regression: `get_evaluation_result` with the `evaluation` and the `item` shows the input, the expected answer, the new answer and the harness's scores with their reasons. In the web app, an evaluation's **Approved failed** filter lists the regressions, and a version's page shows its latest evaluation with a link to the approved items that failed (**2 approved items failed**).
5. **Compare it with the version before.** `compare_evaluations` with the `candidate` evaluation's id pairs its results with the `baseline`'s by Dataset item. Without `baseline`, it takes the latest finished evaluation of another version started before the candidate (an earlier one of the same version when there is none). Both must be `DONE`. It returns both evaluations, `changes` with the `total` and the count of each change, and the items, regressions first, with both results and eval traces (`page`, `pageSize` up to 50):

   | `change` | In AgentLens | Means |
   | --- | --- | --- |
   | `regressed` | **Worse** | Passed in the baseline, failed in the candidate. A result failed by a harness error counts as failed |
   | `fixed` | **Better** | Failed in the baseline, passed in the candidate |
   | `undecided` | **Undecided** | One of the two results is not decided yet |
   | `candidate only` | **New** | The item ran only in the candidate |
   | `baseline only` | **Missing** | The item ran only in the baseline |
   | `unchanged` | **Same** | Both decided the same |

   In the web app, an evaluation's page has a **Compare** view next to **Results** (`?view=compare&change=worse` lists what got worse), the **Evaluations** list has a **Change** column, and a version's page has a **Change** card; the **Versions** list shows each version's **Latest evaluation**.

## Judging what the harness left undecided

1. `get_evaluation` with `result: "UNDECIDED"`. A result someone was asked to review has `review`: `{ reviewId, status, reviewer }`, and the evaluation's `withReviewer` counts the undecided results with a reviewer.
2. For each one, `get_evaluation_result`: `howToJudge`, the input and history, the new run's output and scores, and the expected answer (approved item) or the `original` output with its feedback (open item): the owner's `decision`, `reviews` (each submitted review with its `id`, `reviewer`, `submittedAt`, `grades` and `threads`) and `failedCriteria`, each with `failedBy` (the reviewers who failed it) and `shouldHave` (`{ reviewer, text }`: what each said is wrong, with the right answer only when they knew it). A grade answered **Can't judge** has `grade` and `passed` `null` and is in no failed criterion. `get_trace` on `evalTraceId` when the answer alone doesn't settle it, such as whether a tool was called.
3. Show the user one table and wait for their go-ahead: the item, your verdict, and the reason in one sentence, quoting the answer.
4. `decide_evaluation_result` with `outcome: "PASSED"` or `"FAILED"` for the ones they agree with. A decision cannot be changed. For a result that needs a domain specialist's eye, `request_evaluation_result_review` with `reviewer` (their email, from `get_agent`'s members) and a `note`: it requests their review of the eval trace. Once they submit it, `get_review` with `evalTraceId` reads it. `decide_evaluation_result` refuses a result whose reviews are all still unsubmitted, and takes it once one is submitted. In the web app, an owner does the same on the result with **Mark as passed**, **Mark as failed** and **Request a review**.
5. An open item that passed can become an expected answer: `approve_dataset_item` with its id, once the user confirms. It is refused for an open item that has not passed an evaluation.

## Improving the agent from its Dataset

1. `list_dataset_items` with `status: "OPEN"`, each with its result in the latest evaluation that reported it or is still running it, and `get_dataset_item` for each one's input and `original` output with its feedback: `decision`, `reviews` (`id`, `reviewer`, `submittedAt`, `grades`, `threads`) and `failedCriteria` with `failedBy` and `shouldHave`, as `get_evaluation_result` gives them.
2. Group them by cause and propose the fixes, as in [Reviews](reviews.md). A fix to the instructions, skills or model is a new version in AgentLens when the agent pulls its versions ([Versions](versions.md)); anything else is a change to the code.
3. Try the change on the project's own dataset first, when it has one, as an experiment version: [Experiments](experiments.md).
4. Make the new version, run an evaluation of it, and judge the undecided results.
5. Report the open items that now pass, and every approved item that failed (`compare_evaluations` against the version before lists what got better and worse): a regression is the price of the change, and whether to pay it is the user's call.

## Check it in AgentLens

- After the harness's first run, `get_evaluation` shows `DONE` with `reported` equal to the number of items, and every result has an `evalTraceId`.
- `list_traces` for the agent shows none of the evaluation's traces.
- A result AgentLens refuses is logged by the client as `[AgentLens] The evaluation result of item <id> was rejected: <reason>`.
