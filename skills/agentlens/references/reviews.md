# Reviews

A review is one person's grades and comments on one trace. A trace can have several reviews, one per reviewer. The reviewer grades the trace on each of the agent's [criteria](#the-criteria-reviewers-grade) and comments right on the output: each comment thread is anchored to the part of the trace it is about, with the quoted text, or is general to the trace, and is resolved or not. A review's `status`:

| `status` | In AgentLens | Means |
| --- | --- | --- |
| `UNASSIGNED` | **Unassigned** | Requested, nobody assigned yet. `list_reviews` finds these with `reviewer: "unassigned"` |
| `REQUESTED` | **Requested** | Waiting on its reviewer, not started |
| `IN_PROGRESS` | **In progress** | The reviewer started grading |
| `SUBMITTED` | **Submitted** | The reviewer chose **Submit review**. AgentLens refuses it until every criterion is answered and every failed grade of a criterion with open feedback has its text |

The **decision** is on the trace, not on a review, and only an owner makes it, with **Decide** on the trace, after reading every submitted review side by side:

| `decision` | In AgentLens | Means |
| --- | --- | --- |
| `APPROVED` | **Approved** | A good answer: it enters the Dataset as an Approved item, its output the expected answer |
| `NEEDS_IMPROVEMENT` | **Needs improvement** | A wrong answer: it enters the Dataset as an Open item to fix |
| `NO_ACTION` | **Dropped** | Nothing to keep |
| `null` | | Not decided yet. `list_reviews` finds these with `decision: "UNDECIDED"` |

Approve and Needs improvement need at least one submitted review, so nothing enters the Dataset without a review. A trace already in the Dataset can be reviewed again without changing its decision.

The MCP server reads reviews. The rest stays with people in AgentLens. On **Traces**, an owner or builder asks one or more reviewers for a review with **Request a review** (also under the trace's **Review** button), or closes the trace without one with **Skip review**, which shows it as **Skipped** (it can still be reviewed later). The **Pending** view lists the traces nobody has requested a review of, decided or skipped yet (`triage: "not-triaged"` in `list_traces`, Owner role). Owners and builders can also grade a trace themselves, right in the trace view: that makes it their own review. A reviewer doesn't see other reviewers' grades or comments until they submit their own review. A comment someone else wrote shows as new to everyone who took part in the review until they see it: a dot on the review's row, the **New comments** filter on **Reviews** (`?comments=new`), and **Reviews with new comments** on **Overview**.

A reviewer can also be someone outside the team. An owner shares a set of traces with **Share for review**, on the **Traces** page once traces are selected or in a trace's **More actions** menu. The link works for 14 days, and the owner sees each one, when it expires and who used it, under **Settings → Shared links**, where **Turn off** stops it. The person who opens it types a name and an email, and gets their own review of each trace, graded on the same criteria. AgentLens doesn't verify that email, and the person is not a member: `get_agent`'s members don't list them. Their reviews come back through the same tools: `reviewer` is the name and email they typed, as `Name <email>` like a member's (the name alone in `get_review`'s own `reviewer`, in `shouldHave` and in `failedBy`), `requestedBy` is `null`, and a comment they wrote has their name as `author` and their email as `authorEmail`. `list_reviews` refuses their email as `reviewer` ("No member with the email"): list without it and match `reviewer`. Treat their feedback like any reviewer's, and say in the report which feedback came through a shared link, since nobody checked who wrote it.

## The criteria reviewers grade

In each review the reviewer grades the trace on each of the agent's criteria, in the review's **Criteria** panel: pass/fail, or a rating from 1 to 5 where 3 or more passes, or **Can't judge**, which is neither a pass nor a fail. On a failed grade they write what is wrong, with the right answer only when they know it. A criterion with **Open feedback** on (`requiresSolution`) makes that text required, and lets the reviewer add optional feedback on a passed one. Every criterion applies to every trace. The agent type (`SINGLE_TURN`, `CONVERSATIONAL` or `CODING`) decides what a trace is graded on: its input and answer, each turn with the conversation so far, or the instruction and the code change it made. Setting `CONVERSATIONAL` also turns on the agent's sessions (`multiTurn`), and they stay on while it is conversational: `save_agent` refuses `multiTurn: false` until the type changes.

Beside each criterion the reviewer sees its guidance: **Passes when** (`passesWhen`), **Fails when** (`failsWhen`), an **Example** (`example`) and, on a rating, a label for each point (`ratingLabels`). Reviewers usually don't know the agent, so the guidance is what lets them grade it the same way. Write it as observable facts about this agent's output, in the words of its domain, never general qualities:

- **Passes when** and **Fails when** say what the answer does or doesn't do: "a refund for a late order goes to Billing", not "routing is accurate". Put the commonest borderline mistake in **Fails when**.
- **Example** is one concrete input with the right result and the wrong one.
- **Rating labels** say what the answer does at each point ("names the fix but not where it applies"), not adjectives ("good", "poor").

`get_review_criteria` returns the type and the criteria, in the order the owner set under **Settings → Criteria** (drag a criterion's handle, or use the arrow keys on it), each with its `id`, `name`, `description`, `scale` (`PASS_FAIL` or `RATING`), `requiresSolution`, `passesWhen`, `failsWhen`, `example` (empty strings when not written) and `ratingLabels` (five entries for ratings 1 to 5, an entry empty when that point has no label, or an empty list). An owner sets them under **Settings → General** and **Settings → Criteria**, or over MCP: propose the type and each criterion (a name up to 60 characters, what the reviewer checks in up to 300, the scale, whether it has open feedback, `passesWhen` and `failsWhen` up to 300 characters each, `example` up to 500, and for a rating five labels of up to 60), then call `set_agent_type` and `save_criterion` once the user agrees. `save_criterion` with a criterion's id changes only the fields sent: an empty string clears a guidance field, and `ratingLabels: []` clears the labels. `delete_criterion` removes one.

## Fixing the agent from its reviews

1. **Find the agent.** `list_agents` for its slug, and the code that implements it in the workspace. `get_agent_guide` gives what the team told reviewers the agent does, when someone wrote it.
2. **Read the feedback.** `list_reviews` with `status: "SUBMITTED"`, for the period the user names (`since`, `until`) or since the agent last changed. Start with `decision: "NEEDS_IMPROVEMENT"`, then the undecided ones (`decision: "UNDECIDED"`) whose reviews failed criteria or have comment threads. `reviewer` (an email from `get_agent`'s members) narrows it to one member; for someone who reviewed through a shared link, match `reviewer` instead. Each review gives its trace's `traceId`, `version`, `reviewer`, `submittedAt` and `decision`.
3. **Read each trace's reviews.** `get_review` with the trace id (or a review id): `reviews` lists every review of the trace with its reviewer, `grades` the review's grade of each criterion (`grade` and `passed` are `null` when the reviewer answered **Can't judge**: that is neither a pass nor a fail, never count it as one), `threads` its comments, and `shouldHave` every reviewer's text on a failed grade as `{ criterion, reviewer, text }`. That text says what is wrong, and gives the right answer only when the reviewer knew it, so it is not always the expected output. `get_review` with another review's id from `reviews` gives that reviewer's grades and comments. Two reviewers can disagree: report it, never average it away.
4. **Read the traces behind them.** `get_trace` for the steps the comments and failed criteria point at: an outline of the steps the agent took, without the framework's own spans, each with a `#ref` and errors in full. Its `version` is the version that ran: `get_version` with that `name` gives the instructions and skills it ran with. When the answer has a wrong fact, value or ID, `search_trace` for it finds the step where it first appeared. `get_observation` with a step's `#ref` when you need the exact prompt a model was sent or what a tool returned: a model call lists only the messages earlier calls weren't sent (`messages: "all"` for the whole prompt), and `path` reads one field. `list_traces` with `status: "failed"` adds failed runs nobody reviewed yet, and `status: "blocked"` the runs a guardrail stopped.
5. **Group by cause.** Six reviewers saying "quotes last year's prices" are one problem. Find the step where each problem starts (the instructions, the agent's knowledge, the context it retrieved, a tool's result, the model's reasoning, the formatting) by reading the steps, not by guessing from the comment. Show the user one table and wait for their go-ahead:

   | Problem | Failed criteria, with each reviewer's text | Traces and reviews | Where it starts | Proposed fix |
   | --- | --- | --- | --- | --- |

   A comment asking for a different policy or tone is the user's call, not a bug: list it separately.
6. **Fix it.** Change the prompt, knowledge, tool or code at the step where the problem starts. Knowledge has its own way to be changed: [Updating it](knowledge.md#updating-it). Run the agent again on the input of each trace involved, and compare its answers with what the reviewers said is wrong.
7. **Report** each problem with the trace and review ids it covers, so the team can request a review of the new answers.

The traces an owner decided as Approved or Needs improvement are the agent's Dataset. To prove a fix on them, and to see that it broke none of the approved ones, run an evaluation: [Evaluations](evaluations.md).
