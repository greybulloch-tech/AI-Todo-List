# agent-todo — The AI Command Center

**Codename:** agent-todo
**Status:** Planning (no execution tasks yet — fine-print plan first)
**Started:** 2026-05-08

## The Vision

Grey wants a personal AI command center that:

1. **Talks to him conversationally** — he describes a goal in plain language
2. **Breaks the goal into ordered, step-by-step tasks** — small enough that each step can actually be finished
3. **Pushes those tasks onto a calendar dashboard** — so it's not just a list, it's scheduled time blocks
4. **Keeps refining as Grey works** — when steps slip or change, the agent re-plans

End-state goal: open the app, say *"I want to learn how to build a Lightning wallet by end of month,"* and watch it land on his calendar as a sequence of 30-minute blocks across the next 3 weeks.

## Why This Project Matters

This *is* the meta-project. It's:
- A real shipping target (something to use every day)
- A practical exercise in **AI agents** + **prompt engineering** (Grey's two active learning areas)
- A vehicle for getting fluent in **JS / TS / HTML / CSS** (his stack)

So the plan is paced like a curriculum, not a sprint.

---

## Fine-Print Plan

The plan is split into **phases**. Each phase has an objective, a "done when" definition, and the components it produces. Tasks aren't created in TASKS.md until Grey signs off on the plan.

### Phase 0 — Lock the design (planning, not coding)

**Objective:** Agree on architecture before writing code.

**Decisions to make:**
- **Where it runs.** Pure browser app (HTML/CSS/JS), or local Node/TS server + browser front-end? Trade-off: pure browser = simplest deploy, no API key safety. Node = can hide keys + persist data, more setup.
- **Which LLM API.** Claude (Anthropic) vs. OpenAI vs. local model (Ollama). For an agent that breaks down goals, **Claude is a natural fit** — strong tool-use, long context.
- **How tasks are stored.** Local JSON file? Browser `IndexedDB`? Or use the existing `TASKS.md` as the source of truth so Grey can edit it by hand too? Recommended: TASKS.md as source of truth — keeps it portable and Cowork-friendly.
- **How the calendar surface works.** A custom HTML grid, or render onto Google Calendar / Apple Calendar via ICS file export? For v1: custom HTML grid in the dashboard. ICS export later.
- **How the agent re-plans.** Every interaction? On a button press? Time-based?

**Done when:** A short `DESIGN.md` file in the project answers each of those questions in one sentence.

### Phase 1 — Plain task UI (no AI yet)

**Objective:** Build the dashboard surface that the agent will eventually drive.

**Components:**
- **Project skeleton.** `index.html`, `styles.css`, `app.ts` (compiled to JS). Build via `tsc --watch` — no bundler yet to keep it simple.
- **Task list view.** Read tasks from `TASKS.md` (parse markdown), render them grouped by section (Active / Waiting On / Someday / Done).
- **Calendar grid.** A 7-day grid with 30-min slots. Tasks can be dragged onto slots. Time-block data lives in a sidecar JSON file (e.g. `schedule.json`).
- **Local persistence.** Saving the schedule writes back to `schedule.json`; saving tasks writes back to `TASKS.md`.

**Done when:** Grey can manually add a task, drag it to a calendar slot, refresh the page, and see it where he left it.

### Phase 2 — The agent

**Objective:** Wire up an LLM that can take a high-level goal and return an ordered task breakdown.

**Components:**
- **API client.** A TS module that calls the chosen LLM API. Key handling: hide API key by running a tiny local Node proxy (`server.ts`) so the key isn't in the browser.
- **Goal-to-tasks prompt.** A prompt template that takes a goal + Grey's preferences (from `CLAUDE.md` if available) and returns JSON like `{tasks: [{title, why, estimated_minutes, suggested_day}]}`.
- **Task injection.** Take the JSON, write the tasks into TASKS.md under the right section, with sub-bullets for the "why" and the time estimate.
- **Conversation loop.** A chat panel in the dashboard that Grey can type goals into. Agent replies with the breakdown and offers to add the tasks.

**Done when:** Grey types "I want to learn the basics of prompt engineering this week" into the chat panel and the agent produces a 5-step plan that gets added to TASKS.md with time estimates.

### Phase 3 — Auto-scheduling onto the calendar

**Objective:** The agent doesn't just produce tasks — it places them on the calendar.

**Components:**
- **Scheduling prompt.** Given a list of unscheduled tasks (with time estimates) and the current week's free slots, return a placement plan as JSON.
- **Free-slot detection.** Parse `schedule.json`, find gaps. Respect Grey's preferences (e.g. no early mornings if he says so — read from `CLAUDE.md`).
- **Conflict handling.** When a placement collides with an existing block, ask: bump it, drop it, or split it?
- **Visual cue.** Tasks placed by the agent show with a subtle marker so Grey knows which were AI-suggested vs. self-placed.

**Done when:** A goal goes from chat → tasks → calendar slots in one round trip.

### Phase 4 — Re-planning loop

**Objective:** When work slips or priorities change, the agent updates the plan.

**Components:**
- **Status updates.** Marking a task done / skipped / moved triggers a "re-plan?" prompt.
- **Drift detection.** If today's blocks are still unfinished at end-of-day, the agent suggests how to absorb them into tomorrow.
- **Memory writes.** Lessons learned ("Grey overestimates by 50% on UI tasks") get written into `memory/context/me.md` so future plans calibrate.

**Done when:** Grey can mark something "didn't get to it" and the agent reschedules without him asking.

### Phase 5 — Polish + portability

**Objective:** Make it feel like a real app and easy to back up.

**Components:**
- **Keyboard shortcuts** for common actions.
- **ICS export** so blocks can also live in Apple/Google Calendar.
- **Dark mode** matching the system.
- **Single-binary or Tauri wrap** later if Grey wants a desktop app instead of a folder of HTML.

---

## Open Questions for Grey

These need answers before Phase 0 closes:

1. **Browser-only or Node-backed?** (security vs. simplicity)
2. **Claude, OpenAI, or local model?**
3. **Time-block granularity:** 15-min, 30-min, or 1-hour slots?
4. **Working hours:** what are Grey's typical "deep work" hours so the scheduler can default to those?
5. **Bitcoin overlap:** does this app ever need to know about Lightning / on-chain stuff (e.g. *Bitcoin study* as a recurring goal type), or is BTC kept separate?

When Grey is ready to answer these, the plan moves to execution and we start adding tasks to TASKS.md.

---

## File Layout (proposed)

```
AI todo app/
├── TASKS.md              ← source of truth for tasks
├── CLAUDE.md             ← Grey's memory (already created)
├── memory/               ← deep memory (already created)
├── dashboard.html        ← current placeholder dashboard
├── DESIGN.md             ← Phase 0 output — TBD
├── index.html            ← Phase 1 output — TBD
├── styles.css            ← Phase 1 output — TBD
├── app.ts                ← Phase 1 output — TBD
├── server.ts             ← Phase 2 output (if Node-backed) — TBD
├── schedule.json         ← runtime data — TBD
└── prompts/
    ├── goal-to-tasks.md  ← Phase 2 prompt template
    └── schedule.md       ← Phase 3 prompt template
```

## Notes

- The dashboard.html that's already in the folder is a placeholder from the productivity plugin — the *real* `index.html` from Phase 1 will replace it eventually
- All planning lives here in `memory/projects/agent-todo.md` — keep it edited as decisions firm up
- Don't add execution tasks to TASKS.md until Phase 0 closes
