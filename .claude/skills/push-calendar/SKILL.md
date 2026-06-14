---
name: push-calendar
description: Sync the finalized weekend plan (plans/this_weekend.md) to the NYC Planner Google Calendar via MCP — three commitment tiers (Committed/Partial/Suggestion), with upsert and stale-event cleanup. Use after /tier3-weekend or /plan-now (and /cfo-review).
---

Follow the agent prompt in `agents/push-to-calendar.md` exactly.

Read `agents/shared/constraints.md` first. Default to **interactive mode** (preview table +
confirmation before touching the calendar) unless this is a scheduled/unattended run, in
which case use auto mode per the prompt.
