# Agent Squad

One planning pipeline, two entry points. The tier agents are the **scheduled path**; the
single-pass planner is the **on-demand path**. Both write to the same output files —
whichever ran most recently owns the current plan.

All agents read `shared/constraints.md` first — it is the single source of truth for the
core rules (no pork, noon minimum, splurge flag, home-base logic, etc.), staleness checks,
the restaurant registry schema, and write ownership. Change a rule there, nowhere else.

---

## The Pipeline

```
Tier 1 (monthly)          → plans/skeleton.md
Tier 2 (bi-weekly Tue)    → preferences.md → On the Radar, restaurant registry
Tier 3 (weekly Thu)       → plans/this_weekend.md
        └→ CFO (advisor)  → appends ## Budget Check, updates budget.md ledger
            └→ push-to-calendar → Google Calendar (NYC Planner)
            └→ make-reservation → Resy/OpenTable booking (guardrailed)
```

`/plan-now` (single-pass) replaces the Tier 1+2+3 run for a given week, writing the same files.

| Agent | Skill | Cadence | Owns |
|-------|-------|---------|------|
| `tier-based/tier1_strategic.md` | `/tier1-strategic` | Monthly | `plans/skeleton.md`, 2 sections of preferences.md |
| `tier-based/tier2_tactical.md` | `/tier2-tactical` | Bi-weekly, Tuesday (even ISO weeks) | `preferences.md → On the Radar`, registry entries |
| `tier-based/tier3_week_of.md` | `/tier3-weekend` | Weekly, Thursday | `plans/this_weekend.md` |
| `single-pass/planner.md` | `/plan-now` | On demand | Same files as the tiers |
| `cfo.md` | `/cfo-review` | After Tier 3 / plan-now | `## Budget Check` section, `budget.md` ledger |
| `push-to-calendar.md` | `/push-calendar` | After CFO | Google Calendar |
| `make-reservation.md` | `/book-dinner` | When primary dinner needs booking | Registry booking fields, plan reservation line |

---

## Running the Squad

Two execution surfaces, split by what each agent needs:

### Claude Code cloud routines (scheduled, repo-centric)

For agents that read/write repo state on a cadence. Routines clone the repo fresh, run
autonomously, and commit/push — set the schedule at claude.ai/code/routines or via
`/schedule` in the CLI.

| Routine | Schedule | Runs |
|---|---|---|
| Strategic refresh | Monthly, first Sunday | `/tier1-strategic` |
| Booking scout | Weekly, Tuesday 1pm ET (prompt self-skips odd ISO weeks) | `/tier2-tactical` |
| Weekend plan | Weekly, Thursday 10am ET | `/tier3-weekend` → `/cfo-review` → `/push-calendar` (auto mode) in one session |

The Thursday routine chains planner → CFO → calendar in a single session so the calendar
always reflects the budget-checked plan. The calendar MCP must be added as a connector on
the routine's environment.

### OpenClaw (local gateway, messaging + credentials)

For agents that need local `.env` credentials, a browser, precise one-shot timing, or a
conversation:

- **`/book-dinner`** — Resy/OpenTable credentials live in local `.env`, booking needs a
  headless browser, and reservation drops happen at exact times ("Resy drops at 11am exactly
  14 days out") — schedule those as OpenClaw cron jobs, and have it message Telegram for
  instant confirm/abort.
- **Plan delivery** — after the Thursday routine pushes, the OpenClaw heartbeat notices the
  new commit on `plans/this_weekend.md` and forwards the Hermes-style summary to Telegram.
- **Conversational tweaks** — "swap Saturday dinner" requests handled in chat, then commit.

**Sync rule:** git is the single sync point. OpenClaw pulls before reading and pushes after
writing — it never keeps its own copy of plan state.

---

## Future Extensions (not yet built)

- **Retro agent** — post-weekend conversational check-in (OpenClaw-shaped): what was tried,
  rating → `preferences.md → Feedback Log`, registry `status` → `visited`, ledger
  `Actual $` filled in. Closes the feedback loop.
- **Monarch Money MCP for the CFO** — see the TODO in `cfo.md` and `budget.md`: read live
  flexible budget by category instead of static numbers.
- **Weather re-checker** — Saturday-morning cron that re-pulls the forecast and promotes the
  rain plan if needed.
- **Boys-weekend poll drafter** — drafts the group message with date options from skeleton.md.
- **Coordinator (Option D)** — see `coordinator/`: replace skeleton.md with live calendar
  reads as the source of truth. Cloud routines already cover the scheduling half.

---

## Shared State (do not delete)

| File | Owner | Description |
|------|-------|-------------|
| `shared/constraints.md` | Manual | Single source of truth for rules, schema, write ownership |
| `../preferences.md` | Manual / Tier 1 / Tier 2 (marked sections) | User profile, feedback log, radar |
| `../plans/skeleton.md` | Tier 1 | Strategic anchor: weekend types, boys cadence, lead-time events |
| `../budget.md` | Manual / CFO (ledger) | Monthly budget + spend ledger |
| `../nyc-weekend-planner/restaurant_registry.json` | Tier 2 / make-reservation | Vetted restaurant list |
