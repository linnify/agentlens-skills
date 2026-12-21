# Tasks

A task is something the agent should be able to do ("Add OAuth sign-in to a Next.js app", "Refund a damaged order"), with what is expected of it written in Markdown. Reviewers and evaluations judge the agent's answer against those expectations. A trace tries one task or none, and most traces try none, which is normal. The **Tasks** page shows how well the agent does each one, and the trace list filters by it.

People create and edit tasks on the Tasks page, and add the traces they select on **Traces** with **Add to task**. Over MCP you only add traces to the tasks that exist, and both tools need the Builder role.

## Adding traces to their task

1. **Read the tasks.** `list_tasks` returns each task's id, name and expectations, how many traces try it, and how many traces belong to no task. Like the Tasks page, it counts the latest 200 traces and older reviewed ones.
2. **List the traces without one.** `list_traces` with `task: "none"`, plus the period or filters the user named. Page through them.
3. **Read each one.** `get_trace` for the full input and output. The input usually decides the task; read the steps only when it doesn't.
4. **Match it against the expectations,** not the task's name. When no task fits, leave the trace without one: a wrong task judges the answer against the wrong expectations.
5. **Add them.** `set_trace_task` with `traceIds` (up to 100) and one `task` id. A trace moves out of any other task. All of them change or none do, so one unknown id fails the call. `task: "none"` clears a trace's task.
6. **Report** how many traces went to each task and how many you left without one, with a few examples of those. When several ask for the same thing, suggest the task a person could create for it.

## Check it in AgentLens

`list_tasks` again: the count of traces with no task dropped by what you added. `get_trace` on one of them shows its task.
