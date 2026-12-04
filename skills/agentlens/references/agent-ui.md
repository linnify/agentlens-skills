# Agent UI

An agent's UI is the React view AgentLens renders for that agent's traces: the trace page reviewers comment on, the agent's cells in the reviews table, and the session-turns rail. Without one, AgentLens shows its generic view.

The UI lives in the team's own repository, built with `@linnify/agentlens-ui` and the `agentlens` CLI (`@linnify/agentlens-cli`). `agentlens ui push` uploads it, and AgentLens keeps every pushed version per agent and renders the active one. A push activates its version for that agent: nothing has to be picked in AgentLens.

The work has three phases: gather context, analyze and propose, implement. Write no code before the user has confirmed the proposal from phase 2.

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
2. **Pick sample traces** with the MCP server. `list_traces` with its filters, so the sample covers what the agent really does:
   - old and new (`since`, `until`), since the shape changes as the agent changes;
   - with and without errors (`hasError`);
   - different kinds of request (`topic`, `name`), tenants (`tenant`) and environments;
   - several turns of one conversation (`sessionId`), when the agent is multi-turn.

   Five to ten traces is usually enough. Keep only their ids: don't read their content through `get_trace` beyond what you need to pick them.
3. **Pull them.**

   ```bash
   npx agentlens ui pull --agent support_bot --ids 3f2a…,9c41…,d144…
   ```

   They land in `agentlens/.agentlens/traces/<slug>/`. Without the MCP server, `--latest <1-50>` pulls the newest ones instead; ask the user for older ids too.
4. **Read their shape, not their values.**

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

`input`, `output` and `metadata` are `unknown`: the UI narrows them with type guards. From the shapes, derive:

- **The types the UI reads.** Mark a field optional only when `shape` marks it `?`. Type only what the UI uses. Never `any`.
- **Where each displayed value comes from**: the input, the output, a named observation, or a score.

Then reply with the proposal in a **single message** and wait for confirmation:

1. **The types**, as code blocks.
2. **Feedback fields.** If the user hasn't named them, propose the sections reviewers should be able to comment on. Prefer the parts that carry the agent's judgment (classifications, extracted values, generated text) over mechanical metadata. Each becomes `AgentFeedbackButton` for a section, or `AgentTextFeedback` for long generated text, with a stable `blockId` slug and a human label.
3. **Display fields**, per surface:
   - **Trace page:** the identifying input, then the output sections and how they render (cards, badges, tables, markdown), plus the model calls, tool calls and scores worth showing.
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

- Start with the identifying input, as a typed, scannable block. Never a raw JSON dump of the whole trace.
- Then the confirmed output sections, built from the library's primitives (`Badge`, `Button`, `Collapsible`, `Input`, `ScrollArea`, `Separator`, `Table`, `Tabs`, `Tooltip` and their parts) and `cn`, all imported from `@linnify/agentlens-ui`.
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
- **If the traces are shallow,** keep the layout minimal but scannable. Don't pad it with placeholder sections.
- **In improve mode, change only what was asked.**
- **Don't push, activate or roll back** unless the user asks.

## Completion message

Report:

1. The files created or changed.
2. The agent's slug, and the version `agentlens ui build` printed.
3. The feedback affordances (`blockId`s) added or changed.
4. The type-check and build results, and what you checked in `agentlens ui dev --bundle`.
5. What's left to ship: merging the change, so CI pushes it (or `agentlens ui push`, if the user asked for it), and the CI workflow if the repository doesn't have one yet.
