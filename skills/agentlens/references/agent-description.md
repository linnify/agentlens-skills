# Agent description

An agent's description explains how it works to the people who review its traces: domain specialists, not engineers, who judge whether an answer is right for the business. In AgentLens it is the agent's **Settings → How it works** page, and reviewers open it with the **How this agent works** button on a review. A good one lets a reviewer tell a wrong answer from an answer the agent could never have given.

| Tool | Role | |
| --- | --- | --- |
| `get_agent_guide` with `agent` | Any role | `{ guide }`: `summary`, `steps` (`title`, `description`, `kind`), `data` (`name`, `description`, `kind`), `limits` and `updatedAt`; `guide` is `null` when nobody wrote one |
| `save_agent_guide` with `agent`, `summary`, `steps`, `data` and `limits` | Builder | Replaces the whole description: send every field, even the ones that don't change. Confirm with the user first |

## Writing it

1. **Read the current one.** `get_agent_guide`. When there is one, keep what is still true and change only what the code no longer does.
2. **Read the agent's code:** its instructions or system prompt, its tools, the data sources it reads, its guardrails and handovers. Describe what the code does, not what anyone hopes it does.
3. **Draft it** for a domain person who is not an engineer, in the words of their work:

   | Field | What it holds | Limits |
   | --- | --- | --- |
   | `summary` | What the agent does: who it helps, with what, and what a good answer looks like | Up to 600 characters |
   | `steps` | How it works, in the order the agent works, from what it receives to what it gives back. Each has a `title` starting with a verb, a `description` of what happens and why it matters to a reviewer, and a `kind`: `receive`, `look_up`, `think`, `decide`, `act`, `check`, `hand_off` or `answer` | 2 to 8 steps; `title` up to 60 characters, `description` up to 300 |
   | `data` | What it uses, one card per source, named as the team calls it. Each `description` says what the agent takes from that source. `kind`: `conversation`, `document`, `database`, `system`, `web` or `person` | 1 to 8 cards; `name` up to 60 characters, `description` up to 300 |
   | `limits` | What it doesn't know, won't do or often gets wrong, and what happens then ("It can't see orders older than a year: it asks the customer for the invoice") | 1 to 8 sentences of up to 300 characters |

   Every field is plain text: no Markdown or HTML. Leave out prompt, model, token, tool call, span, API, vector and embedding, and never put code, prompts, secrets, internal URLs or customer data in it.
4. **Show the user the draft** and change it until they agree.
5. **Save it** with `save_agent_guide` once they agree, then `get_agent_guide` to check what was saved: its `updatedAt` is now.

Update it when a change to the agent changes what a reviewer should expect: a new step, a new source, a limit removed or added.
