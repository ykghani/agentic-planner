# Coordinator Agent — Not Yet Implemented

This directory is a placeholder for Option D: a calendar-integrated orchestrator.

## Planned Responsibilities

- **Calendar read/write:** Owns the connection to an external calendar (Google Calendar or
  similar). Reads committed events directly rather than relying on the manually maintained
  `Booked / Committed` table in preferences.md.
- **Sub-agent invocation:** Will invoke tier agents (Option B) as sub-agents on a schedule,
  passing calendar context as input rather than asking agents to infer it from skeleton.md.
- **skeleton.md replacement:** When implemented, the coordinator will make skeleton.md
  redundant — calendar becomes the source of truth for committed dates, boys cadence
  tracking, and lead-time reminders.
- **Proactive triggers:** Will fire Tier 1 automatically when a new event is added to the
  calendar, and Tier 2/3 on schedule without manual invocation.

## Dependencies (not yet available)

- Calendar API access (OAuth or service account)
- Agent-to-agent invocation capability
- Persistent run state (to track last Tier 1 run date, last boys outing, etc.)

## Current workaround

Use Option B (tier-based) or Option C (single-pass) with skeleton.md as the manual
source of truth. Update skeleton.md and preferences.md after each weekend.
