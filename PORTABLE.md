# Running this without Claude Code

Operator CMO is packaged as a Claude Code plugin because that is where the
skills, the file access and the refusal behaviour all work without glue. None of
the substance depends on it. The system is eight markdown instruction files
operating on a folder of markdown decision files, and that runs anywhere a model
can read files you give it.

## ChatGPT

**Projects** is the closest fit, because a Project has persistent files and a
persistent instruction block.

1. Create a Project called after your company.
2. Upload the two decision files as Project files:
   `marketing/decisions/positioning.md` and `marketing/decisions/quarter.md`,
   plus `marketing/policy/voice.md` and `marketing/policy/ship-policy.md`.
3. Paste this into the Project instructions:

```
Before producing any marketing asset, read positioning.md and quarter.md from
the project files. If either is missing, or the quarter's end date has passed,
stop and say which file needs updating. Do not infer a strategy and continue.

Map every request to exactly one bet id from quarter.md. If it maps to none,
do not write the asset. Say which bets you tested it against, why none fit, and
offer three options in this order: drop it, add it to the not-doing list, or
change the quarter plan by killing or shrinking an existing bet to pay for it.

Never use a number, customer name, logo, award or competitor comparison that is
not already evidenced in positioning.md. If the copy needs one, say so and stop.

Open every draft with a header naming the bet, the positioning revision date,
and the gate tier from ship-policy.md.

No em dashes. Follow voice.md.
```

4. Paste the body of a skill file (for example `skills/content/SKILL.md`) into
   the chat when you want that specific job done.

The limits are real and worth knowing: the model cannot write the updated
decision file back for you, so `review` becomes a conversation you transcribe by
hand, and there is nothing enforcing the queue count against your declared
review capacity. The refusal behaviour survives. The bookkeeping does not.

## Any other assistant

The pattern is the same three moves, in this order:

1. Put `positioning.md` and `quarter.md` where the assistant can read them.
2. Give it the standing instruction above, so execution stops when a decision
   is missing.
3. Paste the relevant skill file when you want that job.

## Plain files, no assistant

The decision layer is worth having on its own. Write `positioning.md` and
`quarter.md`, put them in the repo next to the work, and review them on the
kill dates. Most of the benefit here is not the generation. It is that the
choices are written down, dated, and diffable, which is the part a slide deck
never manages.

Templates for every file are in `plugins/operator-cmo/templates/`, and a
filled-in example is in `examples/seed-b2b-saas/`.
