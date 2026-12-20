# Reviews

A review is one expert's feedback on one trace. The expert comments right on the output: each comment thread is anchored to the part of the trace it is about, with the quoted text, or is general to the trace, and is resolved or not. `list_reviews` and `get_review` give a review's `status`, and its decision as `resolution`:

| `status` | In AgentLens | Means |
| --- | --- | --- |
| `UNASSIGNED` | **Unassigned** | Sent for review, no expert yet. `list_reviews` lists these with `status: "OPEN"` and `assignee: "unassigned"` |
| `OPEN` | **In progress** | Waiting on its expert |
| `REVIEWED` | **Reviewed** | Graded, waiting for an owner to decide |
| `CLOSED` | **Closed** | Decided. `resolution` is `APPROVED` (**Approved**: a good answer, added to the Dataset as an Approved item), `NEEDS_IMPROVEMENT` (**Needs improvement**: a wrong answer, added to the Dataset as an Open item to fix) or `NO_ACTION` (**Dropped**: nothing to keep) |

The MCP server reads reviews. The rest stays with people in AgentLens. On **Traces**, an owner or builder sends a trace to an expert with **Send to an expert** (also under the trace's **Review** button), and an owner can instead add a good answer to the Dataset with **Add to Dataset**, or close the trace without a review with **Skip review**, which shows it as **Skipped**. The **Pending** view lists the traces nobody has done any of that to yet (`triage: "not-triaged"` in `list_traces`, Owner role). A **Blocked** run, one a guardrail stopped before it answered, has no answer to add: it is sent to an expert or skipped. In the review, the expert grades, people comment and resolve threads, and an owner decides. A comment someone else wrote shows as new to the review's expert and to everyone else who took part in it, until they see it in the review: a dot on the review's row, the **New comments** filter on **Reviews** (`?comments=new`), and **Reviews with new comments** on **Overview**.

## The criteria experts grade

In each review the expert also grades the trace on each of the agent's criteria, in the review's **Criteria** panel: pass/fail or a rating from 1 to 5 where 3 or more passes. On a failed one they can write what should have happened, which becomes the expected output. A criterion with **Open feedback** on (`requiresSolution`) makes that fix required, and lets the expert add optional feedback on a passed one. Every criterion applies to every trace. The agent type (`SINGLE_TURN`, `CONVERSATIONAL` or `CODING`) decides what a trace is graded on: its input and answer, each turn with the conversation so far, or the instruction and the code change it made. Setting `CONVERSATIONAL` also turns on the agent's sessions (`multiTurn`), and they stay on while it is conversational: `save_agent` refuses `multiTurn: false` until the type changes.

`get_review_criteria` returns the type and the criteria, in the order the owner set under **Settings → Criteria** (drag a criterion's handle, or use the arrow keys on it). An owner sets them under **Settings → General** and **Settings → Criteria**, or over MCP: propose the type and each criterion (a name up to 60 characters, what the expert checks in up to 300, the scale, and whether it has open feedback), then call `set_agent_type` and `save_criterion` once the user agrees. `save_criterion` with a criterion's id changes only the fields sent; `delete_criterion` removes one.

## Fixing the agent from its reviews

1. **Find the agent.** `list_agents` for its slug, and the code that implements it in the workspace.
2. **Read the feedback.** `list_reviews` for the period the user names, or since the agent last changed. Start with the reviews closed as Needs improvement, then the open and reviewed ones with comments. `get_review` for each one's threads.
3. **Read the traces behind them.** `get_trace` for the steps the comments point at: an outline of the steps the agent took, without the framework's own spans, each with a `#ref` and errors in full. Its `version` is the version that ran: `get_version` with that `name` gives the instructions and skills it ran with. When the answer has a wrong fact, value or ID, `search_trace` for it finds the step where it first appeared. `get_observation` with a step's `#ref` when you need the exact prompt a model was sent or what a tool returned: a model call lists only the messages earlier calls weren't sent (`messages: "all"` for the whole prompt), and `path` reads one field. `list_traces` with `status: "failed"` adds failed runs nobody reviewed yet, and `status: "blocked"` the runs a guardrail stopped.
4. **Group by cause.** Six comments saying "quotes last year's prices" are one problem. Find the step where each problem starts (the instructions, the context the agent retrieved, a tool's result, the model's reasoning, the formatting) by reading the steps, not by guessing from the comment. Show the user one table and wait for their go-ahead:

   | Problem | Reviews and traces | Where it starts | Proposed fix |
   | --- | --- | --- | --- |

   A comment asking for a different policy or tone is the user's call, not a bug: list it separately.
5. **Fix it.** Change the prompt, tool or code at the step where the problem starts. Run the agent again on the input of each trace involved, and compare its answers with what the reviewers asked for.
6. **Report** each problem with the trace and review ids it covers, so the reviewers can check the new answers and close their reviews.

To prove a fix on the cases the reviews turned into Dataset items, and to see that it broke none of the approved ones, run an evaluation: [Evaluations](evaluations.md).
