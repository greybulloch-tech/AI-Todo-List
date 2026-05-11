# AI Agents

**Status:** Active
**Why:** Direct input into the agent-todo project — the core thing Grey is building.

## What an Agent Is, Concretely

An agent is an LLM in a loop:

```
1. Read the goal + current state
2. Decide on the next action (call a tool, or finish)
3. Execute the action
4. Observe the result
5. Go back to step 1
```

The "tools" can be: read a file, write a file, call an API, ask the user
a question, place a task on the calendar, etc.

## The Pieces of a Useful Agent

- **System prompt** — tells the agent its role and the rules (e.g. "you only schedule into Grey's stated working hours")
- **Tool definitions** — what actions are available, with strict input schemas (JSON schemas work well)
- **Memory** — persistent knowledge across sessions (this folder's `CLAUDE.md` + `memory/`)
- **Loop control** — when to stop. Either the model says "done", or you cap it at N iterations
- **Observability** — log every step so you can debug bad behavior

## Resources to Work Through

(no tasks added yet — Grey wants the plan first)

- Anthropic's "Building effective agents" post — short, principled overview
- Karpathy's "Intro to LLMs" video — context for why agents are hard
- Build one tiny agent with 1–2 tools to feel how loops behave

## Connection to agent-todo

The project *is* an agent. Specifically:

- **Tools the agent will need:** `add_task`, `move_task`, `place_on_calendar`, `read_calendar`, `update_memory`
- **Loop trigger:** every chat message from Grey
- **Stop condition:** the model returns a final summary message
