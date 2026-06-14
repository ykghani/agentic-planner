---
name: book-dinner
description: Book the primary Saturday dinner from plans/this_weekend.md on Resy or OpenTable via browser automation, with payment guardrails (abort on prepayment, deposits, or tight cancellation windows). Updates the registry and plan file on success.
---

Follow the agent prompt in `agents/make-reservation.md` exactly.

Read `agents/shared/constraints.md` first. Run every pre-flight check and treat the four
abort guardrails as non-negotiable: never enter new card details, never click "pay now",
no deposits ever. One booking per run.
