# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

A prompt-driven NYC weekend planning system. There is no code to build or test — everything is markdown files that serve as agent prompts, shared state, and output documents. "Running" an agent means invoking its skill (e.g. `/tier3-weekend`) or following its prompt file with the specified inputs.

## Architecture

One pipeline, two entry points. The tier agents are the scheduled path; the single-pass planner is the on-demand path. Both write the same output files. See `agents/README.md` for the pipeline diagram and the cloud-routine / OpenClaw execution split.

| Agent prompt | Skill | Cadence | Writes to |
|---|---|---|---|
| `agents/tier-based/tier1_strategic.md` | `/tier1-strategic` | Monthly | `plans/skeleton.md`, `preferences.md` (two sections only) |
| `agents/tier-based/tier2_tactical.md` | `/tier2-tactical` | Bi-weekly, Tuesday | `preferences.md → On the Radar`, restaurant registry |
| `agents/tier-based/tier3_week_of.md` | `/tier3-weekend` | Weekly, Thursday | `plans/this_weekend.md` |
| `agents/single-pass/planner.md` | `/plan-now` | On demand | `plans/upcoming.md`, `plans/this_weekend.md`, optionally `plans/skeleton.md` |
| `agents/cfo.md` | `/cfo-review` | After Tier 3 or `/plan-now` | `## Budget Check` section of `plans/this_weekend.md`, `budget.md` ledger |
| `agents/push-to-calendar.md` | `/push-calendar` | After CFO review | Google Calendar (NYC Planner) |
| `agents/make-reservation.md` | `/book-dinner` | When primary dinner needs booking | `restaurant_registry.json` (status→booked), active plan file |

### Shared State (read by all agents, never deleted)

| File | Owner | Purpose |
|---|---|---|
| `agents/shared/constraints.md` | Manual | **Single source of truth** for core rules, staleness checks, registry schema, write ownership |
| `preferences.md` | Manual / Tier 1 / Tier 2 (marked sections) | Static user profile — dietary, budget, home base logic, interests, feedback log, radar |
| `plans/skeleton.md` | Tier 1 | Strategic anchor — weekend types, boys cadence, committed bookings, lead-time events |
| `budget.md` | Manual (budget) / CFO (ledger) | Monthly weekend budget + spend ledger. TODO: Monarch Money MCP for live budget-by-category |

### Restaurant Registry

`nyc-weekend-planner/restaurant_registry.json` — a persistent list of vetted restaurants. The full write schema (all fields required, including `pork_free`) lives in `agents/shared/constraints.md → Restaurant Registry — Write Schema`.

### Option D — Coordinator (not yet implemented)

Placeholder in `agents/coordinator/`. Planned to replace `skeleton.md` with a live Google Calendar connection. Scheduling is already covered by cloud routines (see `agents/README.md → Running the Squad`).

## Key Constraints (apply to all agents)

Canonical list: `agents/shared/constraints.md` — every agent reads it first. Headline rules: no pork, noon minimum, splurge flag ($200+/person), home base drives all geography, date-night default, ask-don't-guess. Do not restate these rules in agent prompts — reference the shared file.

## Plans Directory

`plans/` holds the active outputs (`this_weekend.md`, `upcoming.md`) and the skeleton (strategic state). Plans follow the naming convention in global CLAUDE.md: `{mm_dd}_description.md` for any new planning documents.

## Credentials

Resy and OpenTable passwords are stored in `.env` (git-ignored). See `.env.example` for required keys. `nyc_planner_calendar_id` is in `preferences.md → System Config`.
