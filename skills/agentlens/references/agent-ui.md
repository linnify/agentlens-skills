# Agent UI

An agent's UI is the React view AgentLens renders for that agent's traces: the trace page reviewers comment on, the trace in an evaluation result's panel, the agent's cells in the Traces, Sessions and Reviews lists, and the turn list of a session review. Without one, AgentLens shows its generic view.

The UI lives in the team's own repository, built with `@linnify/agentlens-ui` and the `agentlens` CLI (`@linnify/agentlens-cli`). `agentlens ui push` uploads it, and AgentLens keeps every pushed version per agent and renders the active one. A push activates its version for that agent: nothing has to be picked in AgentLens.

The work has three phases: gather context, analyze and propose, implement. Write no code before the user has confirmed the proposal from phase 2.

## Who the UI is for

The UI exists for one person: the reviewer who opens a trace and has to decide whether the agent did the right thing. They use it to follow how the agent reasoned and what it did, then approve the trace or say what must change. Every choice on the page serves that decision. A UI that shows everything the trace holds, in the order the agent produced it, doesn't.

Know that reviewer before designing anything. Ask the user when it isn't obvious:

- **Who they are and what they know.** A clinician reviewing a triage agent judges the medical answer. An engineer improving a coding agent judges whether it followed its instructions, read the right knowledge and produced the right change. Reviewers usually weren't there when the agent ran, and often don't know the project or the end user it worked for, so the page has to carry that context.
- **The questions they bring.** Write them down, for example: "Did it read the knowledge it needed?", "Did it follow the flow it was told to?", "Is the pull request what was asked for?", "Is the dose in the answer right?". Each section of the page answers one of them. Drop a section that answers none.
- **What they decide.** Whether the trace was right and, if not, what to change in the agent: its instructions, its knowledge, its tools, its flow.

What follows from that:

- **Show how the agent thought.** Show its reasoning in order, with the actions it took between thoughts. Keep it always visible, never behind a toggle, because it is the story of the run.
- **Lift what carries judgment and fold the mechanics.** The steps the reviewer asks about get their own rows:
  - the knowledge it read;
  - the skills or instructions it loaded;
  - the integrations it called;
  - the files or records it created, changed or removed, with what changed;
  - the messages and documents it produced.

  Routine steps (shell commands, lookups, retries) fold into one light line that opens on click, and a failure stays visible inside it. Group integrations by kind, as one "Linear" or "Google Cloud" row style, not a design per operation.
- **Show what the agent was told,** so the reviewer can compare it with what the agent did:
  - the instructions or system prompt it ran with, which every model call's input carries;
  - the text of a skill or document it read;
  - when the agent follows a set flow, each expected step marked as seen or not seen in the trace.
- **Render text the way the reader reads it.** Show the request, the reply, a pull request body or a generated document as Markdown, never as a JSON dump.
- **Say only what the trace records.** Don't infer that a check passed, that a thought caused the step under it, or that a step was skipped because no matching call shows. Say what is known instead: "not seen in the trace", "searched, not read", "changed by a script, not listed".
- **Keep it simple.** Show the request, then the result under it, then how the agent got there. Add no report, no explanatory prose, and no modes or toggles the reviewer has to learn. Use summary tiles only for the few things the reviewer checks first.

## What AgentLens already shows

The UI is the trace page's Trace view, and AgentLens frames it with the rest. Don't repeat any of this in the UI:

- **The trace header:** the trace's ID, its reviews with their reviewers, the owner's decision, and the review actions; under them, the run's status (completed, blocked, failed, running or unfinished), environment, the version it ran, when it started, its duration, tokens, cost, its session turn and its task; when a step failed, the first one with its error and **Open step**.
- **The Details view,** a tab next to the Trace view:
  - the scores;
  - usage per model: model, provider, calls, tool calls, tokens and cost;
  - the tools used out of those available;
  - the run's IDs: trace, run, thread, resource, session, user, tenant, environment and source;
  - the raw trace.
- **The Spans view:** every step as a tree, with its full input, output and metadata, and each model call as its prompt and every step's answer, for debugging.
- **The review around it:** each review's status and reviewer, the **Criteria** panel where the reviewer grades with each criterion's guidance, the decision, the comment threads, and **How this agent works**, the [agent description](agent-description.md).

Keep the model, timing, token and cost lines, the IDs, a generic list of every step and a raw-data viewer out of the UI. Show one of them only when the reviewer judges the trace by it, such as a cost cap the agent must respect, and then show it as part of that judgment, not in a header.

## Setup

Once per repository. The UI folder is `agentlens/` at the repository root unless the user wants it elsewhere (then pass `--dir <path>` to every command).

```bash
npm install @linnify/agentlens-ui react react-dom
npm install --save-dev @linnify/agentlens-cli typescript @types/react @types/react-dom
npx agentlens ui init --agent support_bot
```

`init --agent <slug>` writes:

```
agentlens/
  .gitignore            .agentlens/, dist/ and .env*.local
  tsconfig.json
  support_bot/          named by the agent's slug in AgentLens
    index.tsx           default-exports the AgentView (a placeholder to replace)
    ui.json             { "name": "Support Bot", "description": "" }
```

- A folder holding a `ui.json` is an agent's UI, and its name is the agent's slug. Other folders hold shared code. `ui.json` needs a `name`; `description` is optional and shows in AgentLens next to the version.
- `--name` and `--description` fill `ui.json`. `init` never overwrites a file, so running it again for a second agent is safe.
- In a monorepo, or a repository that isn't a Node project (a Python agent), run `init --package` too: the folder becomes its own package with `dev`, `build`, `type-check` and `push` scripts. Install the packages and run the commands from inside it.
- `.agentlens/` holds the pulled traces and `dist/` the bundles. Both stay out of git.

The CLI reads `AGENTLENS_API_KEY` and `AGENTLENS_BASE_URL` from the environment, or from `.env.local` in the UI folder or the current folder (gitignored by `init`). The key is any API key of the agent's organization. Ask the user to put it in `agentlens/.env.local` themselves; never ask for it in the chat, and never print it. Set `AGENTLENS_BASE_URL` only for another AgentLens than `https://agentlens.tech`.

## Mode

Check whether `agentlens/<slug>/` exists:

- **Scaffold**: no UI yet. Run all three phases in full.
- **Improve**: the UI exists and the user wants it changed (a new section, a different table cell, feedback on a field, a layout rework).
  - Phase 1 also reads every file in `agentlens/<slug>/` and the shared code it imports.
  - Phase 2's proposal covers only the requested change. Pull more traces when the change touches fields you haven't seen.
  - Phase 3 edits surgically: touch only what the change needs and match the existing files' style.

`get_agent` returns the agent's active pushed UI as `ui` (null when it has none). `agentlens ui versions --agent <slug>` lists every pushed version with its source repository, commit and branch, which tells you where the UI currently lives.

## Phase 1: Gather context

The source of truth is the agent's real traces.

1. **Identify the agent.** Its slug, from the user or `list_agents`. The folder name must match it exactly.
2. **Identify the reviewer** (see **Who the UI is for**): who reviews this agent's traces, what they decide, and the questions they bring. Then read what the agent is told in its repository: its instructions or system prompt, its skills, its tools, and the flow it is meant to follow. That is what the reviewer compares the run against.
3. **Pick sample traces** with the MCP server. `list_traces` with its filters, so the sample covers what the agent really does:
   - old and new (`since`, `until`), since the shape changes as the agent changes;
   - failed runs (`status: "failed"`), and finished runs with failed steps (a listed trace's `failedSteps` above 0);
   - different kinds of request (`task`, `name`), tenants (`tenant`) and environments;
   - several turns of one conversation (`sessionId`), when the agent is multi-turn.

   Five to ten traces is usually enough. Include the agent's typical runs, long and messy ones too, not only the tidy ones: the page has to work on what the reviewer will really open. Keep only their ids: don't read their content through `get_trace` beyond what you need to pick them.
4. **Pull them.**

   ```bash
   npx agentlens ui pull --agent support_bot --ids 3f2a…,9c41…,d144…
   ```

   They land in `agentlens/.agentlens/traces/<slug>/`. Without the MCP server, `--latest <1-50>` pulls the newest ones instead; ask the user for older ids too.
5. **Read their shape, not their values.**

   ```bash
   npx agentlens ui shape --agent support_bot
   ```

   It prints the merged structure of the pulled traces: the turn's input and output, each observation by type and name (its input, output, metadata and usage), and each score by name. Strings print as `string`, or as the shape of the JSON they hold. `?` marks a field some traces lack. Keys that look like data (ids, hashes, e-mail addresses) fold into `[key: string]`. `--ids` narrows it to some traces.

   Traces can hold personal or health data. Never open the pulled files, print a value, or copy one into code, types, tests or fixtures.

If the agent has no traces yet, ask the user where its data comes from. Never invent shapes.

## Phase 2: Analyze and propose

What a UI receives is the contract `@linnify/agentlens-ui` types:

- `trace.turn.input` and `trace.turn.output`: the input and output of the trace's root span, trimmed by AgentLens to this turn. A chat input resent with the whole history keeps only its last user messages, and a checkpointed graph's state output keeps only the messages this run added. Earlier turns live in the session's earlier traces, and in the prompt of each model call.
- `trace.observations`: every step, with `type` (`SPAN`, `GENERATION`, `TOOL`, `AGENT`), `name`, ISO-string times, `input`, `output`, `metadata`, `model`, `usageDetails` and `totalCost`. Model calls and tool calls live here.
- `trace.scores`: every score, with its name, value, data type, source, comment and the observation it's attached to.
- `trace.metadata`: session, user, environment, start and end times, total cost.

The trace is read-only: steps that repeat a value, such as the system prompt every model call resends, share one object. Copy an array before you sort it (`[...messages].sort(...)`), and never write into `input`, `output` or `metadata`.

`input`, `output` and `metadata` are `unknown`: the UI narrows them with type guards. From the shapes, derive:

- **The types the UI reads.** Mark a field optional only when `shape` marks it `?`. Type only what the UI uses. Never `any`.
- **Where each displayed value comes from**: the input, the output, a named observation, or a score.

Then reply with the proposal in a **single message** and wait for confirmation:

1. **The reviewer:** who they are, what they decide, and the questions they bring, each with the section of the page that answers it.
2. **The types**, as code blocks.
3. **Feedback fields.** If the user hasn't named them, propose the sections reviewers should be able to comment on. Prefer the parts that carry the agent's judgment (classifications, extracted values, generated text) over mechanical metadata. Each becomes `AgentFeedbackButton` for a section, or `AgentTextFeedback` for long generated text, with a stable `blockId` slug and a human label.
4. **Display fields**, per surface:
   - **Trace page:**
     - the request, then the result, and how each renders (Markdown, cards, badges, tables);
     - then how the agent got there: its reasoning, the steps that get their own row, what folds into a light line, and what the agent was told, when the reviewer compares against it.

     Leave out what AgentLens already shows.
   - **`input` cell:** the single most identifying input value.
   - **`output` cell:** a brief output summary.
   - **`evals` cell:** a compact score summary. Leave it out to keep AgentLens's default score cell.

   Cells render inside table rows, so keep them to about one line.

In improve mode, scope the proposal to the change: restate what changes and what stays, and skip what it doesn't touch.

Iterate until the user approves, then move to phase 3.

## Phase 3: Implement

### Files

In `agentlens/<slug>/`:

```
index.tsx                  default-exports the AgentView
ui.json                    name and description
<agent>.types.ts           the confirmed types and the helpers that pick values out of the trace
<agent>.trace.tsx          the trace page
<agent>-<part>.tsx         further pieces (scores, tool calls, cells), only when needed
```

Files are kebab-case and named after the agent (`support-bot.trace.tsx`). Code several agents' UIs share goes in a folder of `agentlens/` without a `ui.json`.

### The view

```tsx
import { AgentFeedbackProvider, type AgentTraceSummary, type AgentView } from '@linnify/agentlens-ui';

import { SupportBotTrace } from './support-bot.trace';
import { answerText, requestText } from './support-bot.types';

const view: AgentView = {
  Trace: ({ trace, feedback }) => (
    <AgentFeedbackProvider value={feedback}>
      <SupportBotTrace trace={trace} />
    </AgentFeedbackProvider>
  ),
  columns: [
    {
      id: 'input',
      header: 'Input',
      Cell: ({ trace }: { trace: AgentTraceSummary }) => <span>{requestText(trace.turn.input)}</span>
    },
    {
      id: 'output',
      header: 'Output',
      Cell: ({ trace }: { trace: AgentTraceSummary }) => <span>{answerText(trace.turn.output)}</span>
    }
  ]
};

export default view;
```

- `feedback` is `null` outside a review. The feedback components then render nothing, and the page must still read well.
- AgentLens recognises the column ids `input`, `output` and `evals`, ignores others, and keeps its default cell for a missing one. A `Cell` receives the trace summary, which has no observations: read only `turn`, `metadata` and `scores` there.
- Wrap a tree that uses tooltips in `TooltipProvider`. A UI bundles its own Base UI, so AgentLens's providers don't reach it.

The SDK repository's [`examples/agent-ui/support_bot`](https://github.com/linnify/agentlens-sdk/tree/main/examples/agent-ui/support_bot) is a full UI to mirror: model calls, tool calls, scores, markdown and feedback.

### The trace page

- Lay it out for the reviewer's questions, in the order they ask them, following **Who the UI is for**. Start with the request, as a typed, scannable block, then the result under it. Never a raw JSON dump of the whole trace.
- Then how the agent got there. Its reasoning stays visible, the steps the reviewer asks about get their own rows, and routine steps fold into a light line that opens on click. Design for the typical run, not the tidiest: in a long run most steps are routine, and the page must stay readable when only a few rows stand out.
- Build every section from the library's primitives (`Badge`, `Button`, `Collapsible`, `Input`, `ScrollArea`, `Separator`, `Table`, `Tabs`, `Tooltip` and their parts) and `cn`, all imported from `@linnify/agentlens-ui`.
- Wire the confirmed feedback fields with `AgentFeedbackButton` and `AgentTextFeedback`, using the agreed `blockId`s and labels. They emit `data-feedback-block` and `data-feedback-highlight`, which AgentLens scrolls to. Never render those attributes yourself.
- For scores, reuse `ScoreCard`, `ScoreGrid` and `DefaultScorePanel` before building new ones. For LangChain-shaped messages, use `getMessageRole` and `getMessageTextContent`.
- A UI reads only the trace it is given: it never fetches, and never holds secrets, API keys or endpoints.

### Styling and dependencies

- Use Tailwind utilities over the design tokens (`bg-muted`, `text-foreground`, `border`). Never hardcode colors, never add global CSS.
- Lay out by the space the trace gets, not the viewport. AgentLens renders `Trace` inside an inline-size container named `agentlens-trace`, so use named container variants (`@2xl/agentlens-trace:grid-cols-2`, `@max-[700px]/agentlens-trace:hidden`) instead of `sm:`, `md:`, `lg:` or `@media`. Always name the container: an unnamed `@md:` queries whatever container AgentLens nests the UI in. The unprefixed classes are the narrow layout, which is also what cells get.
- The bundle's stylesheet is scoped to `[data-agentlens-template]`: the UI's root and `TooltipContent`'s positioner. Anything else portalled out of the root must carry that attribute to be styled.
- `react`, `react/jsx-runtime` and `react-dom` come from AgentLens. Every other import is bundled into the UI, so add a dependency only when it earns its weight.

### Verify

1. **Type-check:** `agentlens ui build` bundles without type-checking. Check the types with `npx tsc -p agentlens`, against the `tsconfig.json` that `init` writes (or `npm run type-check` in a package made with `init --package`).
2. **Build:** `npx agentlens ui build` prints `<slug> → <version>` for each UI and writes `agentlens/dist/<slug>/index.js` and `index.css`.
3. **Render:** `npx agentlens ui dev --bundle` builds, then serves the playground on http://localhost:3011 (`--port` for another), loading the bundles the way AgentLens does. Without `--bundle` it renders the source with hot reload, which is quicker while writing. On the pulled traces, check:
   - the trace page as a **review**: add a section thread and a text-range thread, and click each to scroll to its anchor;
   - as a **read-only review** and with **no review**;
   - the agent's table cells;
   - the light and dark themes.

   When the playground runs on another machine than the user's browser, start it with `--host`.
4. **Read it as the reviewer.** In the playground, open the longest and messiest pulled trace. Answer each of the reviewer's questions from the page alone, without AgentLens's Details or Spans view. Fix the gap when a question has no answer on the page, or when a row suggests more than the trace records. For an agent with long runs, also ask a second agent, one without your context, for a critical read from the reviewer's seat.

Fix any failure before reporting success.

## Shipping

Pushing publishes: the version becomes what everyone opening the agent sees. Push only when the user asks, and usually let CI do it from the main branch (see **Pushing agent UIs from CI** in `SKILL.md`), so each version records the repository, commit and branch it came from.

```bash
npx agentlens ui push                     # every UI in the folder, or --agent <slug>
npx agentlens ui push --no-activate       # upload without switching the agent to it
```

`push` builds first. It prints `<slug> → <version> pushed, active`, or `unchanged (already pushed)` for a UI whose bundle didn't change. It fails when the key's organization has no agent with that slug: create the agent first, or rename the folder to its slug.

To roll back:

- `npx agentlens ui versions --agent <slug>` lists the pushed versions, newest first, with `*` on the active one. `list_agent_ui_versions` returns the same over MCP.
- `npx agentlens ui activate --agent <slug> --version <version>` makes an older version active; `--none` stops using a pushed UI.
- In AgentLens: the agent's **Settings → Template**, section **Pushed UI**, with **Activate** and **Stop using**.
- Over MCP: `activate_agent_ui` with a version, or `null`. Confirm with the user first.

Each of these needs the Builder role in AgentLens, or an API key for the CLI.

## Guardrails

- **Never commit trace data.** `.agentlens/` and `dist/` stay gitignored. Never paste a value from a trace into code, types, tests or fixtures.
- **Never mock data** in the UI. The pulled traces are only for inferring shapes.
- **Change shared code only when a UI needs it**, and check that every UI importing it still builds and renders.
- **Don't work around the contract.** If a UI needs something `@linnify/agentlens-ui` doesn't give it, raise it with the user.
- **No comments** unless the project's conventions or the user ask for them. One that's needed explains why, or a constraint the code can't show; never what a line does.
- **Don't repeat what AgentLens already shows:** model, timing, tokens, cost, IDs, the raw trace.
- **Don't claim more than the trace records.** A step with no trace of it is "not seen", never "skipped" or "passed".
- **If the traces are shallow,** keep the layout minimal but scannable. Don't pad it with placeholder sections.
- **In improve mode, change only what was asked.**
- **Don't push, activate or roll back** unless the user asks.

## Completion message

Report:

1. The reviewer the UI is for, and the questions it answers.
2. The files created or changed.
3. The agent's slug, and the version `agentlens ui build` printed.
4. The feedback affordances (`blockId`s) added or changed.
5. The type-check and build results, and what you checked in `agentlens ui dev --bundle`.
6. What's left to ship: merging the change, so CI pushes it (or `agentlens ui push`, if the user asked for it), and the CI workflow if the repository doesn't have one yet.
