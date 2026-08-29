---
description: Show the state of the marketing system: decisions, bets, queue depth, review capacity and what to do next.
---

# /cmo

Read the marketing workspace and report its state. Do not produce anything.

Read, if present:

- `marketing/decisions/positioning.md`
- `marketing/decisions/quarter.md`
- `marketing/policy/ship-policy.md`
- `marketing/briefs/`, `marketing/drafts/`, `marketing/log/`

Report, in this order:

1. **Decisions.** Positioning rev date and whether it is past its next review.
   Quarter, its end date, and days remaining. Count of `TBD` and `unverified`
   lines in positioning.md.
2. **Bets.** Each bet id, its metric, and the next kill check date.
3. **Queue.** Briefs open, drafts unreviewed, and the weekly review capacity
   from quarter.md. Say plainly whether the stack is inside capacity or behind.
4. **Blocked.** Any skill that cannot run right now, and the one command that
   unblocks it.
5. **Next.** One sentence. The single most useful next action.

If `marketing/` does not exist, say so and point at `/operator-cmo:start`,
which walks the whole setup in five steps rather than dropping the operator
into the first skill with no context.

Arguments: `$ARGUMENTS`
