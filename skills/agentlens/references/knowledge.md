# Knowledge

An agent's knowledge is what it has to know to do its work: the flows it must be able to carry out, written as Markdown files in folders. AgentLens holds it as **areas**. An area is one folder: a `KNOWLEDGE.md` at its root, whose frontmatter has the area's `name` and a `description` of when to read it, and any other files and folders beside it.

```text
refunds/
├── KNOWLEDGE.md          what the area covers and which file to read for what
├── eligibility/
│   └── index.md
└── exceptions/
    ├── index.md
    └── damaged-items.md
```

- `name` is lowercase letters, numbers and single hyphens, up to 64 characters. An area holds up to 200 files and 5 MB.
- Each change to an area is its next number (`#4`), and a number never changes. A version of the agent takes one number of each area, the way it takes its skills.
- **Knowledge or a skill?** A skill is instructions the agent's framework loads as a skill. Knowledge is files your code pulls and places where the agent reads them.

## Pulling it

Needs a `@linnify/agentlens-client` with `client.knowledge`; upgrade one that lacks it.

```ts
import { AgentLensClient } from '@linnify/agentlens-client';

const client = new AgentLensClient({ agent: 'support_bot' });

const knowledge = await client.knowledge.pull({ label: 'production' });
await knowledge.writeTo('.agentlens/knowledge');               // ['/app/.agentlens/knowledge/refunds', ...]
```

| Call | Pulls |
| --- | --- |
| `pull()` | The latest number of every area |
| `pull({ version: 'v1.5' })`, `pull({ label: 'production' })` | The numbers that version takes |
| `pull({ version })` | The same, for a version from `versions.get()` or `experiment.version()` |
| `pull({ names: ['refunds'] })` | Only these areas; rejects when one isn't there, naming the ones that are |
| `list()` | Each area's `name`, `number`, `description` and `createdAt`, without the files; takes `version` or `label` too |

- Each area is `{ name, number, description, createdAt, files }`, and each file `{ path, encoding, content }`, `utf8` or `base64`.
- **Pull it where the files are needed.** A sandbox agent takes them when its snapshot or image is built; an agent that reads them from disk takes them at start; one with no file access puts `KNOWLEDGE.md`, or the files it needs, in its prompt. Nothing is cached, so don't pull on every request.
- **An agent that runs on versions pulls the knowledge of the version it runs**, `pull({ version })`, so its traces name the setup that ran. Pull the latest numbers only when the agent doesn't use versions.
- **Tell the agent what it has.** Give it each area's `name`, `description` and folder, so it opens a `KNOWLEDGE.md` when the work calls for it and follows the links from there.
- `writeTo(dir)` replaces each area's folder and leaves the rest of `dir` alone. Write to a gitignored folder, and empty it first when an area deleted in AgentLens must go too.
- To know whether a build is out of date, keep the numbers it was built from and compare them with `list()`.
- **AgentLens Studio holds no knowledge.** While `AGENTLENS_BASE_URL` points at the studio, pull with a client of its own, `new AgentLensClient({ agent, apiKey, baseUrl: 'https://agentlens.tech' })`, by label or by name: a version read from the studio lists no areas, so `pull({ version })` gives none.

Without the SDK, the same is in the API, with the API key: `GET /api/v1/agents/<slug>/knowledge` (`?version=` or `?label=`) lists the areas, and `GET /api/v1/agents/<slug>/knowledge/<name>` (`?number=`) returns one with its files.

## Reading and changing it

People do it on the agent's **Knowledge** page, and you do it over MCP. Every tool needs the Builder role, and each one that writes is the user's call.

| In the web app | Over MCP |
| --- | --- |
| **Knowledge** lists the areas; an area's page shows its files, its numbers and the versions using it, with **Download #N** as a zip | `list_knowledge`, then `get_knowledge` with `name` (`number` for an older one). It answers with the file paths: read `KNOWLEDGE.md` with `paths`, then the files it points to. `includeFiles` returns them all |
| **New area**: drop a folder, a zip or files, or write it there. A folder with several areas creates each one | `create_knowledge_version` with every file of one area (`{ path, content, encoding? }`, paths from the area's folder) and a `note` |
| **New version** on an area, or **Start from #N** on an older number: edit, add, rename and remove files, or upload over them | `edit_knowledge` with `name`, the `files` to add or replace (each with its full content), the paths to `remove` and a `note`. The rest is copied from the latest number, or from the one `from` gives |

- Prefer `edit_knowledge` for an existing area: `create_knowledge_version` replaces the whole folder, so a file you leave out is gone from the next number.
- Both answer `status: "created"` with the new number, or `status: "unchanged"` when the files are the same as the latest number's.
- A new number reaches an agent that runs on versions only through a new version: `create_version` with the area's name in `knowledge`, at its latest number ([Versions](versions.md#making-a-version)). Name every area the version needs, not only the changed one.
- A number that a version uses can't be deleted.

### Moving knowledge into AgentLens

1. Give each folder in the repository a `KNOWLEDGE.md` with `name` and `description`. The description says when to read the area, not what is in it.
2. Save each one with `create_knowledge_version`, or have the user drop the parent folder on **New area**.
3. Make a version that takes them, and have the user promote it.
4. Replace the files in the repository with a pull, run the agent, and check it reads them.

## Check it in AgentLens

`list_knowledge` shows each area at the number you saved. After a pull, the folders on disk hold the same files, and `list()` the same numbers. A trace of an agent that runs on versions shows, on its version, the areas and numbers it took.

| Error | Fix |
| --- | --- |
| `[AgentLens] There is no knowledge area "refund" to pull for support_bot. The areas are: order-tracking, refunds.` | Fix the name, or make a version that takes the area |
| `[AgentLens] Pulling the knowledge of support_bot failed: HTTP 404 …` | The version or label in the message doesn't exist |
| `[AgentLens] Missing API key, so the knowledge of support_bot can't be pulled. Set AGENTLENS_API_KEY.` | Load `AGENTLENS_API_KEY` before the pull |
