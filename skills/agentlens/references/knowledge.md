# Knowledge

An agent's knowledge is what it has to know to do its work: the flows it must be able to carry out, written as Markdown files that guide it. AgentLens holds it as **areas**. An area is one folder: a `KNOWLEDGE.md` at its root, whose frontmatter has the area's `name` and a `description` of when to read it, and more Markdown files beside it or in subfolders. Only `.md` files go in: a script belongs in a skill or in the agent's code, and what an image or a PDF says is written out.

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
- **Knowledge or a skill?** A skill is instructions the agent's framework loads as a skill. It can hold scripts and other text files. Knowledge is Markdown your code pulls and places where the agent reads it.

## Pulling it

Needs `@linnify/agentlens-client` 0.16.0 or later; upgrade an older one.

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

- Each area is `{ name, number, description, createdAt, files }`, and each file `{ path, content }`, always Markdown.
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
| **New area**: drop a folder, a zip or `.md` files, or write it there. A folder with several areas creates each one. Files that are not Markdown are left out and listed | `create_knowledge_version` with every Markdown file of one area (`{ path, content }`, paths from the area's folder) and a `note`. Any other file type is refused |
| **Start from #N** on an area's number: edit, add, move, rename and remove files. Or **Upload #N** with the area's whole folder. Both end in a review of what changed | A whole area, or more than a few small files: [through a draft](#changing-an-area-in-a-draft). A small change that needs no second look: `edit_knowledge` with `name`, the `files` to add or replace (each with its full content), the paths to `remove` and a `note`. The rest is copied from the latest number, or from the one `from` gives |
| **Save draft**, in the editor or after an upload. The draft sits above the numbers, with **Publish #N** and a way to discard it | `pull_knowledge` and `push_knowledge_draft`, then `publish_knowledge_draft` or `discard_knowledge_draft` |

- Never use `create_knowledge_version` to change an existing area: it replaces the whole folder, so a file you leave out is gone from the next number.
- `create_knowledge_version` and `edit_knowledge` answer `status: "created"` with the new number, or `status: "unchanged"` when the files are the same as the latest number's.
- A new number reaches an agent that runs on versions only through a new version: `create_version` with the area's name in `knowledge`, at its latest number ([Versions](versions.md#making-a-version)). Name every area the version needs, not only the changed one.
- To rename or move a file with `edit_knowledge`, put its old path in `remove` and send it at the new one in `files`. An area can't be renamed: save it under the new name as a new area, and the user deletes the old one in the web app.
- A number that a version uses can't be deleted.

What to write, and how a change is agreed and saved: [Updating it](#updating-it).

### Changing an area in a draft

An area can have one draft, shared by every builder of the agent. It has no number: agents, `client.knowledge.pull()` and `create_version` never get it, so you can save to it as often as the work needs. You change it as files in a local folder, and the files never go through the conversation.

1. **Pull.** Call `pull_knowledge` with the area's `name` and run the `command` it returns in a temporary or gitignored folder. The area lands in a folder with its name. It is the draft when the area has one, else the latest number. Keep the `revision` it answers with (a draft) or the `number` (no draft).
2. **Edit** the files with your own tools: change, add, move and delete them. Only `.md` files are saved.
3. **Push.** Call `push_knowledge_draft` with that `revision`, or with the number as `from`, and run its `command` in the folder that holds the area's folder. The whole folder becomes the draft, so a file you deleted is gone from it.
4. **Check the reply.** `added`, `changed` and `removed` must be exactly what you meant to change; `leftOut` lists files that were not saved. Keep the new `revision`.
5. **Go again.** Edit the same folder and push with the last `revision`. In a new session, or after someone else saved, pull into an empty folder first.
6. **Publish** when the user agrees: `publish_knowledge_draft` with the last `revision` and a `note`. The draft becomes the next number. `discard_knowledge_draft` deletes it for the whole team instead.

- **When someone saved after your pull, nothing is saved** and the reply names them. Pull the draft into another folder, make your changes on it, and push that. Never fetch a new revision only to push the old folder: that undoes their work.
- **When the push answers with a `latest` above `basedOn`,** someone published a number after the draft started, and publishing the draft would undo it. Pull that number (`number`) into another folder, bring its changes into yours, and push again before publishing.
- **A command works for 15 minutes and holds a secret.** Run it as it is, right away, and never write it to a file or a commit. Call the tool again for a new one.
- The commands need `curl`, `zip` and `unzip`, and access to AgentLens from your shell. Without them, read with `get_knowledge` or `get_knowledge_draft`, and send only what changes with `save_knowledge_draft` (`files`, `remove`, and the `revision` you read).
- A draft is of an area that exists. A new area starts as `#1` with `create_knowledge_version`.

### Moving knowledge into AgentLens

1. Give each folder in the repository a `KNOWLEDGE.md` with `name` and `description`. Move the Markdown files as they are, and ask the user where the others go. Then offer to [review each area](#reviewing-an-area).
2. Save each one with `create_knowledge_version`, or have the user drop the parent folder on **New area**.
3. Make a version that takes them, and have the user promote it.
4. Replace the files in the repository with a pull, run the agent, and check it reads them.

## Updating it

The agent reads an area before it does the work, and follows it over its own judgment. Every line costs something in every run that opens the area, and a wrong one is followed as faithfully as a right one. So little goes in: only what passes the tests below, and only what the user approved.

### What belongs in it

A line goes in when all four hold:

1. **Every run of the flow must follow it.** The test is not "this answer was good" but "an answer that does it another way is wrong".
2. **The agent can't know it otherwise.** It isn't in its instructions, in a skill or in a tool's description, and a capable model wouldn't do it unprompted.
3. **It is a rule, not a case.** It holds for a customer, an order or a document nobody has seen yet, and can be said without naming the one it came from.
4. **The user approved it.**

Everything else has another home:

| The candidate is | It goes |
| --- | --- |
| What the agent must know for one flow or topic: the steps, who decides, the limits, the exceptions, and why | In the knowledge |
| What holds in every run, whatever it is about: its role, its tone, what it never does | In the instructions (`create_instructions_version`) |
| A procedure the agent's framework loads as a skill | In that skill (`create_skill_version`) |
| How to call a tool: its parameters, what it returns | In the tool's own description, in the agent's code |
| A value that changes: a price, stock, the status of an order | In a tool that reads it when it is needed |
| A limit that must hold even when the model gets it wrong | In the agent's code. The knowledge says it in a line, so the agent can explain it |
| What a capable model already does | Nowhere |

### Making the change

1. **Get what, why and from where.** What the agent must do differently, the reason, and the source: the user's words, a policy document, or what [reviewers flagged](reviews.md#fixing-the-agent-from-its-reviews). A rule without its reason is applied wrongly to the first case it doesn't list. A source gives you candidates, never text: find the rule behind an example or a comment, and state that. Ask only for what you can't read.
2. **Read what is there.** `list_knowledge` for every area's description, then [pull](#changing-an-area-in-a-draft) each area the change touches and read it whole in the folder. When it has a draft the user didn't mention, ask whether to continue it. Read `get_instructions` too, and look for the subject in the areas next to it: a rule that already exists is sharpened where it stands, never said a second time.
3. **When the change contradicts what is there, stop and ask** which one holds, and why. Never leave both.
4. **Propose, and wait.** Show one table, with what you left out in it too, so the user can overrule you in either direction. Write each rule the way it will read in the file:

   | # | Rule | Where it goes | Why every run must follow it |
   | --- | --- | --- | --- |
   | 1 | A gift card is refunded to a new gift card, never to a bank card | `refunds/eligibility/gift-cards.md`, replaces "Gift cards are never refunded" | The policy changed; sending it to a bank card pays out a gift card |
   | 2 | Answer in a warm tone | Instructions | It holds in every run |
   | 3 | Refund order 1042 in full | Nowhere | One case |

   Only approved rows are written. When the user asked you for a draft to look at, the draft is where they read the proposal: write the rows, push, show the table with it, and publish only what they approve. When the writing brings up another rule, it is a new row to ask about, never a sentence added along the way.
5. **Write it** ([below](#how-to-write-it)), then read back every sentence you added against the four tests and cut what fails. Check that each relative link in the files you changed, and each link to a file you moved or removed, points at a file of the area: saving doesn't report a broken one.
6. **Save it as a draft** with `push_knowledge_draft`, and tell the user what changed and that the draft is on the area's page in **Knowledge**. Work through their remarks on the same draft. To try it before it has a number, run the agent on the folder you pushed from, when it can read its knowledge from a folder.
7. **Publish each area once,** when the user agrees, with a `note` that says what the agent now does differently.
8. **Prove it.** Make a version that takes the new number, then run it on the inputs that showed the problem, and as an [evaluation](evaluations.md) when the agent has a Dataset: a new rule can also break answers that were right. Then the user promotes it. An agent that doesn't use versions takes the new number at its next pull, so run it on those inputs before it goes live.
9. **Report** the rules the agent now follows and the file each is in, what stayed out and why, and each area's new number.

### How to write it

Write for an agent in the middle of the work, handling a case you have never seen.

- **The rule, when it applies, and why.** "Ask for a photo when an item arrived damaged, because the carrier pays only with one." An agent that knows why handles the case the rule doesn't list.
- **Say what to do,** in the order it is done, and name the tool where a step calls one. Don't repeat the tool's parameters. After "never", say what to do instead.
- **Words before examples.** One example, after the rule, only when the words can be read two ways. Make it up: no real customer's name, order, message or other personal data. Whoever can pull the knowledge reads it.
- **Link, don't copy.** What another file or area says is linked. Two copies of a rule end up saying different things.
- **Add by replacing.** Look first for the rule this one sharpens, merges with or makes obsolete, and edit that. A file that grows with every change stops being read.
- **`KNOWLEDGE.md` is the map.** It says what the area covers, holds what every run of the flow needs, and links each file with when to read it. The detail goes in the files, so the agent opens only the one its case needs. When what a file covers changes, so does its line there.
- **`description` decides whether the area is read at all.** Write when to read it, in the words a request would use ("Use when a customer asks for their money back, disputes a charge, or wants to return an order"), not what is in it. When the area starts to cover something new, change it too.
- **A new file is rare, a new area rarer.** Try a file that exists first, then a new one in an existing area. A new area is for what the agent needs at another moment, with a `description` of its own.

### Reviewing an area

When the user asks to review or shorten an area, read it whole and put every rule in the same table with one verdict, and wait for their go-ahead:

- **Keep:** it passes as it stands.
- **Shorten:** the rule is buried in explanation or examples. Keep it and its reason.
- **Merge:** another file or area says it too. Keep one and link it.
- **Move:** it belongs in the instructions, a skill, a tool or the code. Take it out of the area only once it is there.
- **Ask:** it contradicts another rule, or nobody can say why it is there.
- **Cut:** one case, a value that changes, or what a model does anyway.

A review shortens, moves and removes. A new rule it brings up is its own row.

## Check it in AgentLens

`list_knowledge` shows each area at the number you saved. After a pull, the folders on disk hold the same files, and `list()` the same numbers. A trace of an agent that runs on versions shows, on its version, the areas and numbers it took.

| Error | Fix |
| --- | --- |
| `[AgentLens] There is no knowledge area "refund" to pull for support_bot. The areas are: order-tracking, refunds.` | Fix the name, or make a version that takes the area |
| `[AgentLens] Pulling the knowledge of support_bot failed: HTTP 404 …` | The version or label in the message doesn't exist |
| `[AgentLens] Missing API key, so the knowledge of support_bot can't be pulled. Set AGENTLENS_API_KEY.` | Load `AGENTLENS_API_KEY` before the pull |
