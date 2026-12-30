# Studio

AgentLens Studio runs AgentLens on the developer's own machine. It holds a local copy of the agents they build, with their versions, instructions and skills, pulled from AgentLens. The agent sends its traces to it and runs its experiments against it, through the same `/api/v1` routes as AgentLens, so only `AGENTLENS_BASE_URL` changes. Everything stays in a SQLite database in the project, `.agentlens/studio.db`, until the developer pushes or sends it.

Use the studio to try changes while building: run the agent, read its traces, run experiments, make instructions, skills and versions. Use AgentLens itself for what the team shares: reviews, evaluations, the Dataset, tasks, [knowledge](knowledge.md#pulling-it), and moving `production`. A version pushed from the studio takes no knowledge: make a version that needs it in AgentLens.

## Starting it

The studio comes with the `agentlens` CLI (`@linnify/agentlens-cli`), Node 22.13 or later. It works as the developer, with their role on each agent, so they sign in first:

```bash
npx agentlens login                 # --base-url <url> for another AgentLens, such as http://localhost:3000
npx agentlens studio                # --port 4100 by default; --host to listen beyond this machine
```

- `login` prints a link. The user opens it in any browser, signs in and allows access. The browser then goes to an address on `127.0.0.1`, which may not load on their machine: they copy the whole address, or only its `code=` value, and paste it at the prompt within 10 minutes. On the same machine the CLI catches it itself. The user does this step: never ask them to paste the code into the chat.
- The sign-in is the user's, kept in `~/.agentlens/credentials.json` (`AGENTLENS_CREDENTIALS_FILE` moves it), never in the project. `agentlens whoami` shows who they are and their role on each agent; `agentlens logout` signs them out.
- Start it from the project's folder: the database goes in `.agentlens/` there. Add `.agentlens/` to `.gitignore`.
- On start it pulls every agent the user is a Builder or Owner of and prints them, then `AgentLens Studio is running at http://127.0.0.1:4100`.

It refuses to start, and says what to do, when:

| Message | Fix |
| --- | --- |
| Not signed in, or the sign-in expired | `agentlens login` |
| AgentLens doesn't answer | The studio has no offline mode: check the connection or `--base-url` |
| `<email> is only a Reviewer on its agents at <url>, and the studio needs the Builder or Owner role on at least one.` | An Owner makes them a Builder of the agent in **Settings → Members**, then they run `agentlens studio` again |

## Pointing the agent at it

Run the agent with the studio's address. The SDK needs an API key to send, but any value works there:

```bash
AGENTLENS_BASE_URL=http://127.0.0.1:4100 AGENTLENS_API_KEY=local pnpm dev
```

- Variables set in the shell win over the project's `.env` for Node's `--env-file` and dotenv, so the cloud settings can stay in `.env`.
- Traces, scores and experiment items land in the studio, and none reach AgentLens. The studio keeps only traces of agents it pulled.
- Versions are pulled from the studio the same way, by name or by label, so an agent on [versions](versions.md) runs the studio's copy: its `production` is the one pulled from AgentLens.

**Check it:** run the agent once naming no version. The studio's **Traces** page shows the trace with the `production` version's name, and the agent's traces in AgentLens show nothing new.

## Experiments against it

The project's experiment script works unchanged ([Experiments](experiments.md)): `client.experiments.create()`, `client.experiment(id).item()` and `version()` answer from the studio. An experiment never leaves the studio; only traces the developer sends do.

- **Create one** from the script, or with the studio's MCP tool `create_experiment`: a version as it is, a label's version, a change to one (model, effort, instructions, skills), or no version for a script that runs the agent its own way. The **Experiments** page has no button for it, the same as in AgentLens.
- **Compare**: the **Compare** tab of an experiment, the same as in AgentLens. **Compared with** picks the baseline, the experiment made just before by default. It shows each score, latency, cost and tokens as before → after, and every case as Worse, Mixed, Better, Changed, New, Missing or Same.
- **Save as version** on an experiment that tried a change makes it a local version.

## The studio's MCP server

The studio serves an MCP server at `http://127.0.0.1:4100/mcp` (Streamable HTTP, no sign-in, answering only requests to this machine), so you can drive experiments on it. For Claude Code:

```bash
claude mcp add --transport http agentlens-studio http://127.0.0.1:4100/mcp
```

It has the cloud server's tools that make sense locally, with the same names, inputs and outputs: `list_agents`, `get_agent`, `list_traces`, `get_trace`, `get_observation`, `create_experiment`, `update_experiment`, `delete_experiment`, `list_experiments`, `get_experiment`, `list_experiment_items`, `compare_experiments`, `list_versions`, `get_version`, `create_version`, `add_label`, `remove_label`, `get_instructions`, `create_instructions_version`, `list_skills`, `get_skill`, `create_skill_version`. The differences:

- Instructions, skills and versions made in the studio have no number (`null`) until pushed. Each result carries `origin`: `local` or `cloud`.
- `production` can't be moved in the studio.
- Reviews, evaluations, the Dataset, tasks and review criteria aren't there: use the cloud server for them.

The loop is the one in [Trying a change](experiments.md#trying-a-change), on the studio's tools: read the failed items of the baseline and their traces, write the change, `create_experiment` with it as an experiment version, run the project's script with the id, then `compare_experiments`. Writing to the studio changes only the developer's copy, so these calls are part of the work.

When the studio is signed in, seven more tools change AgentLens or the local copy. Call them only when the user asks:

| Tool | What it changes |
| --- | --- |
| `pull_agents` | The local copy: pulls every agent the user builds again |
| `push_instructions` `{ agent, id, note? }` | AgentLens: local instructions become its next number |
| `push_skill` `{ agent, id, note? }` | AgentLens: a local skill version, all its files, becomes the next number |
| `push_version` `{ agent, version, note? }` | AgentLens: a local version (id or name), with its unpushed instructions and skills first |
| `remake_version` `{ agent, version, name }` | The local copy: pulls, then makes a refused version again under a new name, on AgentLens's latest instructions and skills |
| `send_traces` `{ agent, traceIds }` | AgentLens: local traces arrive as plain traces with environment `local`, marked sent |
| `reset_agent` `{ agent, confirm? }` | The local copy, for good. Without `confirm: true` it changes nothing and lists what would be lost |

## Pull, push, send and reset

Each agent's **Sync** page in the studio shows the user's role, when the agent was last pulled, and every local item not pushed yet.

| | In the studio | What happens |
| --- | --- | --- |
| **Pull** | **Pull all agents** on **Sync**, or **Pull agents from AgentLens** in the account menu | Refreshes the cloud copies of versions, labels, instructions and skills. Local items not pushed are kept |
| **Push** | **Push** on a local item's page, or on **Sync** | The item becomes the next numbered one in AgentLens with a note on what changed, and is marked **Pushed** with its number. A version pushes its unpushed instructions and skills first and arrives with no label: the user promotes it on its page there. An item identical to the latest number counts as already pushed. A version made from instructions or skills older than AgentLens's latest is refused before anything is pushed: **Make it again** builds it on the latest under a new name, then push that one |
| **Send** | **Send to AgentLens** on a trace's row, page or panel, on an experiment's run, or in the bar for several selected | They arrive as plain traces of the agent, with their steps, scores and version, and environment `local`; the experiment stays local. The action then becomes **Send again**, which updates it, and **More** on the trace has **Open in AgentLens**. One trace over 15 MB can't be sent. A trace there with a review, or in the Dataset, is left as it is |
| **Reset** | **Reset to AgentLens** under Danger zone on **Sync**, or `agentlens studio reset --agent <slug>` (`--yes` without a terminal) | Replaces the agent's local versions, labels, instructions and skills with AgentLens's. It first lists every unpushed item it will drop, and the user confirms by typing `reset` in the studio, or `y` in the terminal. Versions an experiment ran, with what they use, all traces and all experiments are kept |

**Check a push in AgentLens:** the agent's **Instructions** page shows the new number, with the note, and **Versions** shows the new version without a label. Over the cloud MCP server, `create_instructions_version` and `create_skill_version` answer `status: "unchanged"` for text or files the same as the latest number.

## What stays in AgentLens

Reviews and comments, the Dataset, tasks, review criteria, evaluations and the harness, sessions as conversations, the agent's settings and members, agent UIs, and moving `production`. The studio shows every trace with the default trace view, and **Promote in AgentLens** on a pushed version opens its page there.
