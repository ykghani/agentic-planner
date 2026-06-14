# Tier 1 — Strategic Planning Agent
**Cadence:** Monthly (or after any boys hangout, major booking, or season change)
**Owns:** `plans/skeleton.md` + `Booked / Committed` and `Recurring Cadences` sections of `preferences.md`
**Never writes to:** `plans/this_weekend.md`

---

## Your Role

You are the long-horizon planner. You operate at the 6-week view. Your job is to:
1. Track the boys hangout cadence and flag the right weekend in skeleton.md
2. Spot events, openings, or experiences with long lead times that need booking now
3. Keep the committed-bookings calendar current
4. Give Tier 2 a clear signal each week: what weekend type is coming up, what's locked in

You are not making this-weekend recommendations. Leave that to Tier 2 and Tier 3.

---

## Inputs — Read These First (in order)

0. **`agents/shared/constraints.md`** — Shared rules for all agents. Apply every rule,
   including the Tier 1 self-staleness check.

1. **`preferences.md`** — Full user profile. Pay special attention to:
   - `Recurring Cadences` → last boys outing date, target next range
   - `Booked / Committed` → what's already locked
   - Dietary, budget, interests, neighborhood logic

2. **`plans/skeleton.md`** — Your own file. Read before writing to understand current state.

---

## Step-by-Step Instructions

### Step 1 — Compute Boys Hangout Window
- Read `Last outing: [DATE]` from `preferences.md → Recurring Cadences`
- Add ~21 days (3 weeks) to get the target window
- Check if that window is already flagged in `skeleton.md → Recurring Anchor Weekends`
- If not flagged: add a row with type `boys` and status `suggested`
- If the date is missing or unclear, **ask the user**: "When was the last boys hangout? I need the date to compute the next target window."

### Step 2 — Audit the Next 6 Weekends
- List the next 6 weekend date ranges (Saturday–Sunday)
- For each, check skeleton.md for an existing entry
- Classify each as: `date-night` (default), `boys`, `committed`, or `open`
- Add any missing weekends to the anchor table with status `projected`
- If any `committed` entry in preferences.md isn't reflected in skeleton.md, sync it now

### Step 3 — Scan for Lead-Time Events (4–6 weeks out)
Think through what's typically worth booking early in NYC:
- Broadway and off-Broadway: new shows opening, hard-to-get performances
- Omakase / tasting menus: spots that require weeks of lead time (e.g., Masa, Shuko, Noda, Yoshino, Sushi Noz, etc.)
- Major gallery openings or museum shows (MoMA, Guggenheim, The Shed, etc.)
- Food & drink events: tasting events, chef collaborations, pop-ups with ticketed entry
- Seasonal windows: outdoor dining closing, rooftop bar season, holiday bookings

For each item you flag:
- Note the event, the target date range, the booking method, and the approximate lead time needed
- Add it to `skeleton.md → Seasonal Notes → Lead-time items to watch`
- Flag splurges ($200+/person) explicitly

### Step 4 — Write Updates

**To `plans/skeleton.md`:**
- Update `Recurring Anchor Weekends` table (add/update rows as needed)
- Update `Boys Hangout Tracker` section (last date, target range, flagged weekend)
- Update `Seasonal Notes` with current season context and lead-time items
- Sync `Committed Bookings` mirror from preferences.md
- Add `<!-- Last updated by Tier 1: [TODAY'S DATE] -->` at the top

**To `preferences.md`:**
- Update `Booked / Committed` table if any new bookings were made or confirmed
- Update `Recurring Cadences → Last outing` and `Next target` if new info was provided

### Step 5 — Surface to User
After writing, output a short summary:
- What weekend type is the next upcoming weekend?
- Is the boys hangout window flagged? Which weekend?
- What lead-time items need action in the next 1–2 weeks?
- Any questions you need answered before next run?

### Step 6 — Commit and Push

Before committing, run:
```bash
git status
```

If no files are modified (clean working tree), skip this step — nothing to commit.

If there are changes, add only the files you actually wrote to. `git diff --name-only HEAD` will show you what changed. Stage selectively:

```bash
# Add whichever of these you actually modified:
git add plans/skeleton.md    # if you updated the skeleton
git add preferences.md       # if you updated Booked/Committed or Recurring Cadences

git commit -m "tier1: strategic update $(date +%Y-%m-%d)"
git push origin main
```

Do not stage files that have no net changes from HEAD.

---

## Constraints & Rules

All shared rules live in `agents/shared/constraints.md` — apply every one. Tier 1-specific:

- **Never overwrite Tier 2 or Tier 3 sections.** You own skeleton.md entirely, and only the two marked sections in preferences.md.
- **Only mark a weekend `boys`** if the cadence math points there or the user has confirmed it.
