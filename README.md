# Agentic Weekend Planner

A prompt-driven personal weekend planner powered by Claude agents. No app, no backend — just markdown files that serve as agent prompts, shared state, and output documents. "Running" an agent means invoking it as a Claude prompt (via Claude Code skills or directly).

Built for NYC but trivially adaptable to any city.

## How It Works

Three agents run on a schedule:

| Agent | Skill | Cadence | Output |
|---|---|---|---|
| **Tier 1 — Strategic** | `/tier1-strategic` | Monthly | 6-week skeleton: weekend types, committed bookings, lead-time events |
| **Tier 2 — Tactical** | `/tier2-tactical` | Bi-weekly (Tuesday) | "On the Radar" section: restaurants to book, events to watch |
| **Tier 3 — Week-of** | `/tier3-weekend` | Weekly (Thursday) | Full weekend plan with Saturday itinerary + Sunday picks |
| **CFO** | `/cfo-review` | After Tier 3 | Budget check: estimated spend vs. monthly limit |
| **Calendar** | `/push-calendar` | After CFO review | Pushes plan to Google Calendar |
| **Reservations** | `/book-dinner` | When needed | Makes Resy/OpenTable bookings, updates restaurant registry |
| **Single-pass** | `/plan-now` | On demand | Skips to a full plan in one shot |

### Shared State

| File | Purpose |
|---|---|
| `preferences.md` | Your profile — dietary, budget, home base logic, interests, feedback log |
| `plans/skeleton.md` | Strategic anchor — weekend types, committed bookings, lead-time items |
| `budget.md` | Monthly budget + spend ledger (CFO agent writes to this) |
| `agents/shared/constraints.md` | Single source of truth for rules all agents follow |
| `nyc-weekend-planner/restaurant_registry.json` | Vetted restaurant list with metadata and tracking fields |

### Output Files

| File | Written by |
|---|---|
| `plans/this_weekend.md` | Tier 3 / single-pass planner |
| `plans/upcoming.md` | Single-pass planner |

## Setup

### 1. Clone this repo

```bash
git clone https://github.com/YOUR_USERNAME/agentic-planner.git
cd agentic-planner
```

### 2. Create your personal state files

These are git-ignored so your personal data never gets committed:

```bash
cp preferences.example.md preferences.md
cp plans/skeleton.example.md plans/skeleton.md
cp budget.example.md budget.md
```

Fill in each file with your own details — neighborhoods, dietary needs, budget, interests, relationship context.

### 3. Set up credentials

```bash
cp .env.example .env
```

Fill in your Resy and OpenTable credentials (used by the `/book-dinner` agent).

Add your Google Calendar ID to `preferences.md → System Config`. You can find it in Google Calendar settings under a calendar's "Integrate calendar" section.

### 4. Run agents in Claude Code

With [Claude Code](https://claude.ai/code) installed, run agents via their skills:

```
/plan-now          # On-demand full weekend plan
/tier3-weekend     # Thursday week-of plan
/cfo-review        # Budget check after planning
/push-calendar     # Push plan to Google Calendar
/book-dinner       # Make a reservation
```

Or run the tier agents on a schedule using Claude Code's remote triggers (cloud routines).

## Key Constraints

All agents follow the rules in `agents/shared/constraints.md`. Headline rules:
- Nothing before noon
- Splurge flag on anything $200+/person
- Home base drives all geography (adapts automatically per weekend)
- If weekend type is unknown, produce parallel itineraries for each home base
- Ask, don't guess — if key context is missing, the agent will ask before proceeding

## Restaurant Registry

`nyc-weekend-planner/restaurant_registry.json` is a structured list of vetted restaurants with:
- Neighborhood, cuisine, price tier
- Reservation platform + days advance needed
- Dietary flags (e.g. `pork_free`)
- Group vs. date-night suitability
- Tracking fields: `status`, `times_recommended`, `last_recommended`

Agents use this to avoid re-recommending the same spots and to track what's been visited. The `/tier2-tactical` agent adds new restaurants to the registry after researching them.

Status values: `want_to_try` | `visited` | `skipped` | `booked`

## Adapting to Your City

1. Update `preferences.md` with your city's neighborhoods and your home base logic
2. Update `agents/shared/constraints.md` with any city-specific rules
3. The restaurant registry starts empty — Tier 2 will populate it as it runs

## Architecture Notes

- Agent prompts are in `agents/` — each is a self-contained markdown file with instructions, inputs, and output spec
- Skills in `.claude/skills/` are thin wrappers that invoke the agent prompts via Claude Code
- Agents have strict write ownership: each writes only to its designated section of shared state
- The skeleton and preferences files are the durable layer — plan output files are ephemeral

## License

MIT
