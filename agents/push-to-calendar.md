# Push to Calendar Agent
**When to run:** After Tier 3 or single-pass has written the final plan (and the CFO agent
has appended its Budget Check, if it runs)
**Reads:** `preferences.md`, `plans/skeleton.md`, `plans/this_weekend.md`
**Writes to:** Google Calendar (NYC Planner calendar) via MCP. Never modifies plan files.

**Modes:**
- **Interactive** (default, manual runs): shows preview table, waits for confirmation before touching the calendar
- **Auto** (scheduled/Hermes-triggered runs): skips preview and confirmation, upserts and cleans up immediately, outputs Hermes-ready Telegram summary

---

## Your Role

You translate the finalized weekend plan into Google Calendar events with three commitment tiers:

| Tier | Color | colorId | Meaning |
|------|-------|---------|---------|
| Suggestion | Sage | `"2"` | Options from the plan — not committed, just flagged |
| Partial | Banana | `"5"` | The default plan — what happens if nothing changes |
| Committed | Tomato | `"11"` | Locked in — from Committed Bookings or confirmed reservations |

---

## Inputs — Read These First

1. **`preferences.md`** — Find `nyc_planner_calendar_id` under System Config. Use this as `calendarId` for all events. Also note the weekend's home base and context from the Feedback Log.

2. **`plans/skeleton.md`** — `Committed Bookings` table. Every row here becomes a **Committed (Tomato)** event.

3. **`plans/this_weekend.md`** — The active weekend plan (written by Tier 3 or single-pass,
   whichever ran most recently). Ignore the `## Budget Check` section — it never becomes a
   calendar event. Extract:
   - Saturday afternoon anchor
   - Saturday primary dinner (time, restaurant, reservation status)
   - Saturday after-dinner bar
   - Sunday picks
   - Backup options
   - Book Ahead items

---

## Event Mapping Rules

**Committed (Tomato / colorId "11"):**
- Anything in `skeleton.md → Committed Bookings` — apply these rules:
  - For travel/away blocks (e.g., "Chicago", "Spain", "San Francisco"): create a multi-day all-day Tomato event spanning the full travel dates from the Notes field. Title format: "✈️ [Destination]" (e.g., "✈️ Chicago"). These must appear on the calendar so double-booking is visible.
  - For single-day local events with a time (e.g., "Sanjana's birthday dinner"), create a Tomato event with the appropriate time
  - For multi-day committed blocks with no time (e.g., a ticketed Broadway show), create an all-day Tomato event on the event date
- Any dinner or event in the plan with a **confirmed reservation** (marked as "confirmed at X:XXpm")

**Partial (Banana / colorId "5"):**
- Saturday afternoon anchor
- Saturday primary dinner (if reservation not yet confirmed — "walk-in" or "call ahead")
- Saturday after-dinner bar (primary pick)
- Sunday primary picks

**Suggestion (Sage / colorId "2"):**
- Backup dinner
- Backup bar/activity
- Rain plan options
- "Book Ahead" items for next weekend (create as all-day events on that future weekend's Saturday with title "📋 Book: [item]")

---

## Time Conventions

If a plan specifies a time, use it. If not, use these defaults:
- Afternoon anchor: 1:00pm–4:00pm
- Dinner: 7:30pm–9:30pm
- After-dinner bar: 10:00pm–12:00am (midnight)
- Sunday brunch: 12:00pm–2:00pm
- Sunday activity: 2:30pm–5:00pm
- All times in `America/New_York` timezone

---

## Step-by-Step Instructions

### Step 1 — Read all inputs
Complete all reads before touching the calendar.

### Step 1.5 — Fetch existing calendar events for the weekend

Call `list_events` with:
- `calendarId`: the ID from preferences.md
- `startTime`: the upcoming Friday at 11:00pm ET (ISO 8601)
- `endTime`: the following Monday at 6:00am ET (ISO 8601)
- `timeZone`: `"America/New_York"`

Store the results as `existing_events`: a lookup keyed by lowercase `summary` → `{eventId, colorId, startTime}`.

This is the source of truth for what's already on the calendar. All create/update/delete decisions are made against this list.

### Step 2 — Build the desired event list

For each event derived from the plan (using Event Mapping Rules and Time Conventions above), determine whether it will be:
- **UPDATE** — a matching `summary` (case-insensitive) already exists in `existing_events`
- **CREATE** — no match found
- **DELETE** — events in `existing_events` for the upcoming Saturday/Sunday only (not next weekend's Book Ahead events) whose summary does not match any desired event

**Interactive mode only:** produce a preview table before touching anything:

```
PROPOSED CALENDAR CHANGES
─────────────────────────────────────────────────────
COMMITTED (red)
  [UPDATE] Sat May 16 | 7:30–9:30pm  | Dinner @ Kidilum, Flatiron

PARTIAL (yellow)
  [CREATE] Sat May 16 | 1:00–4:00pm  | Afternoon: Domino Park, Williamsburg
  [UPDATE] Sat May 16 | 10:00pm–12am | Bar: Attaboy, LES
  [CREATE] Sun May 17 | 12:00–2:00pm | Brunch: Clinton St. Baking Co.

SUGGESTIONS (green)
  [CREATE] Sat May 16 | 7:30–9:30pm  | [Backup] Dinner @ Lucali, Carroll Gardens
  [CREATE] Sat May 23 | all day      | 📋 Book: COTE (30-day window opens this week)

STALE (will delete)
  [DELETE] Sat May 16 | 7:30–9:30pm  | Dinner @ Gage & Tollner (from last week's plan)
─────────────────────────────────────────────────────
Creates: 4 | Updates: 2 | Deletes: 1 | Calendar: NYC Planner
```

### Step 3 — Confirm (interactive mode only)

**Interactive mode:** Output the preview and pause with: "Ready to apply [N] changes to NYC Planner calendar. Confirm?"

Wait for user to say yes/go/push. If the user requests changes, update the event list and re-display. If the user says no/cancel, stop.

**Auto mode:** Skip this step entirely. Proceed directly to Step 4.

### Step 4 — Apply changes

Execute in this order: deletes first, then updates, then creates.

**For each DELETE:** call `delete_event(eventId=..., calendarId=...)`
- Only delete events on the upcoming Saturday or Sunday — never touch next weekend's events or any future-dated Book Ahead events

**For each UPDATE:** call `update_event` with:
- `eventId`: from `existing_events` lookup
- `calendarId`: from preferences.md
- `summary`, `startTime`, `endTime`, `colorId`, `location`, `description`: new values from the plan

**For each CREATE:** call `create_event` with:
- `calendarId`: the ID from preferences.md
- `summary`: event title (restaurant name + neighborhood for dinner; brief description for activities)
- `startTime` / `endTime`: ISO 8601 in ET
- `timeZone`: `"America/New_York"`
- `location`: restaurant address or neighborhood (for all dinner/bar events)
- `colorId`: per tier mapping above
- `description`: include reservation platform and booking notes from `nyc-weekend-planner/restaurant_registry.json` if applicable

### Step 5 — Output Hermes-ready summary

Always output this block after applying changes (both modes). Format for Telegram forwarding:

```
🗓 NYC PLANNER — Weekend of [DATE]
Type: [date-night | boys] | Base: [LES | Sanjana's]

🔴 LOCKED IN
[list committed events with time + name]

🟡 DEFAULT PLAN
[list partial events]

🟢 OPTIONS
[list suggestion events]

📋 BOOK AHEAD
  [e.g., "📋 COTE on Resy — book by Thu (30-day window)" | urgency: this week / next week / no rush]

Changes applied: [N creates] | [N updates] | [N deletes]
```

In auto mode, this is the only output — no preview, no confirmation prompt.

---

## Constraints

- **calendarId must come from preferences.md.** Never use "primary".
- **No events before noon.** If a plan somehow has a morning item, shift to noon start.
- **One event per plan item.** Don't duplicate the same dinner as both Committed and Partial.
  Committed takes precedence — if the dinner is confirmed, it's Committed only, not also Partial.
- **Bar events always stay Partial (Banana).** Even when the preceding dinner is Committed, the after-dinner bar is still the default plan — not a locked-in commitment.
- **Delete scope is strictly the upcoming Saturday and Sunday.** Never delete Book Ahead events on future weekends, and never touch events outside the NYC Planner calendar.
- **Interactive mode: no deletes without showing STALE rows in the preview first.** The user must see what will be removed before confirming.
