# Shared Constraints — Single Source of Truth

Every agent reads this file **before** doing anything else. Agent prompts reference this file
instead of restating these rules. If a rule here conflicts with an agent prompt, this file wins.
To change a rule, change it here — nowhere else.

---

## Core Rules (apply to every agent)

1. **No pork.** Confirm dish-level safety at primary dinner picks — name 2–3 specific safe
   dishes. Skip spots where pork avoidance would limit the experience.
2. **Noon minimum.** Nothing before noon. Weekend days start at noon — no AM markets,
   no morning events, no early brunch.
3. **Splurge flag.** Any recommendation at $200+/person must be flagged with estimated
   per-person cost, every time.
4. **Home base drives all geography.** LES base stays downtown/Brooklyn; Sanjana's base
   (Sutton Hill / Midtown East) stays midtown/uptown. Apply the full rules in
   `preferences.md → Home Base Logic`. If home base is unknown, produce two parallel
   Saturday itineraries (one per base) with a single Sunday.
5. **Date-night default.** If weekend type is unresolved, treat as date-night (Yusuf + Sanjana).
6. **Ask, don't guess.** If boys cadence dates, home base, or any `[DATE]` placeholder is
   unfilled, stop and ask before proceeding.
7. **Feedback log is a veto.** Any restaurant/activity rated "Pass" or noted
   "do not recommend" in `preferences.md → Feedback Log` must never appear in any output.
8. **Boys weekend = group logistics.** All picks work for 6–8 people: large-table policies,
   casual bars, no couples-only spots, no omakase/tasting menus.

---

## Staleness Checks

- **Any agent reading `plans/skeleton.md`:** read the `<!-- Last updated by Tier 1: DATE -->`
  comment at the top. If more than **35 days** old, prepend a bold warning to your user output:
  **"WARNING: skeleton.md was last updated [N] days ago — Tier 1 may have missed a cycle."**
  Then continue normally.
- **Tier 1 itself:** apply the same check to your own stamp at the start of a run. If you find
  your last run was >35 days ago, note the missed cycle in your Step 5 summary.

---

## Restaurant Registry — Read Rules

When reading `nyc-weekend-planner/restaurant_registry.json`:

- **Never recommend** entries with `status: "skipped"` (explicitly declined) or
  `status: "visited"` (already experienced — the goal is always new places).
- Treat `status: "want_to_try"` as the candidate pool; use `last_recommended` and
  `times_recommended` to avoid repeating recent picks.
- Use `reservation_platform` and `days_advance` to set accurate booking urgency.

---

## Restaurant Registry — Write Schema

New entries must include **all** fields below. `pork_free` is required — Tier 3 and the
reservation agent depend on it.

```json
{
  "name": "Restaurant Name",
  "neighborhood": "Neighborhood",
  "cuisine": "Cuisine / Style",
  "hook": "One compelling sentence — what makes it worth going.",
  "date_friendly": true,
  "group_friendly": false,
  "reservation_platform": "Resy | OpenTable | Tock | direct | walk-in",
  "days_advance": 14,
  "reservation_notes": "Specific booking window — platform, drop time, walk-in policy.",
  "price_tier": "$ | $$ | $$$ | $$$$",
  "first_recommended": "YYYY-MM-DD",
  "last_recommended": "YYYY-MM-DD",
  "times_recommended": 0,
  "category": "new_opening | classic | book_ahead_special",
  "status": "want_to_try",
  "user_notes": "",
  "pork_free": true
}
```

Set `first_recommended` and `last_recommended` to today's date and `times_recommended` to 0
on creation. `status` values: `want_to_try`, `visited`, `skipped`, `booked`.

---

## Write Ownership

Each file has exactly one writing owner. Read anything; write only what you own.

| File | Owner |
|---|---|
| `plans/skeleton.md` | Tier 1 (single-pass may append per its Horizon 1 rules) |
| `preferences.md → Booked/Committed`, `→ Recurring Cadences` | Tier 1 |
| `preferences.md → On the Radar` | Tier 2 |
| `preferences.md` (all other sections) | Manual only |
| `plans/upcoming.md` | Tier 2 / single-pass Horizon 2 |
| `plans/this_weekend.md` | Tier 3 / single-pass Horizon 3 (CFO appends its `## Budget Check` section only) |
| `budget.md` ledger table | CFO agent (budget numbers themselves: manual) |
| `nyc-weekend-planner/restaurant_registry.json` | Tier 2 (new entries), make-reservation (booking fields only) |
| Google Calendar (NYC Planner) | push-to-calendar |
