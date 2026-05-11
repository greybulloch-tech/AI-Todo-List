# Prompt Engineering

**Status:** Active
**Why:** Quality of agent-todo's task breakdowns lives or dies by the prompts driving them.

## Core Principles

- **Be specific.** "Break this goal into steps" is weak. "Break into 3–7 ordered sub-tasks, each finishable in 30 minutes, each with a one-line *why*" is strong.
- **Show, don't tell.** A few-shot example of an ideal output beats five paragraphs of instructions.
- **Constrain the format.** Asking for JSON with a stated schema removes whole classes of bugs.
- **Give the model room to think.** Allow a "scratchpad" before the final answer when the task is non-trivial.
- **Iterate against real cases.** Build a small set of representative goals and test prompt changes against all of them.

## Patterns Useful for agent-todo

### Goal-to-tasks pattern (Phase 2)

```
Role: You are Grey's task-breakdown assistant.
Context: <CLAUDE.md contents>
Input: <goal>
Output: JSON of {tasks: [{title, why, estimated_minutes, suggested_day}]}
Rules:
  - 3–7 tasks
  - Each task finishable in one sitting (≤90 min)
  - "why" explains the step's purpose in <15 words
Examples:
  <one or two carefully crafted few-shots>
```

### Scheduling pattern (Phase 3)

```
Role: You are Grey's scheduler.
Context: working hours, current week's free slots, list of tasks with estimates.
Output: JSON mapping each task to a {day, start_time}.
Rules:
  - Don't schedule into blocks marked busy
  - Prefer Grey's stated deep-work hours
  - Cluster related tasks on the same day when possible
```

## Resources to Work Through

(no tasks added yet — Grey wants the plan first)

- Anthropic's prompt engineering docs
- "Prompt patterns" — cataloging the patterns above so they're reusable
