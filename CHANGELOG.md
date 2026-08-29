# Changelog

## 0.2.0 · 2026-08-29

Answers the first round of feedback: out of the box v0.1 was a neutral
framework, and the parts that make it worth running were left as blank
templates for the operator to fill in.

- **`start` skill.** Guided first run in five steps, one question cluster at a
  time, with a visible checkpoint after each. Reads the repo before asking
  anything, so the operator corrects a draft instead of composing from nothing.
  Ends by deliberately triggering a refusal so the behaviour is seen once
  rather than explained twice.
- **`references/operator-playbook.md`.** The positions the decide-layer skills
  fall back on when an answer is thin: fit before behaviour, prefer the bet
  that compounds, one local reference before scaling spend, quarters not
  sprints in enterprise, protect the pipeline URLs before a replatform. Each
  rule links to the published argument behind it. Wired into `positioning`,
  `quarter`, `brief` and `review`.
- **`templates/voice-operator-preset.md`.** A filled-in voice file with the
  AI-slop bans in place, offered by `content` when the voice file is missing or
  still empty. Writing to a blank voice file produces competent generic copy,
  which is the most expensive kind.
- **`PORTABLE.md`.** How to run the same system in ChatGPT Projects or any
  other assistant, with the standing instruction block to paste, and an honest
  account of what is lost: the refusal survives, the bookkeeping does not.
- `/cmo` now points a cold start at `/operator-cmo:start` rather than dropping
  the operator into the first skill with no context.

## 0.1.0 · 2026-08-28

First release.

- Three layers: decide, do, learn.
- Eight skills: `positioning`, `quarter`, `brief`, `content`, `outbound`,
  `visibility`, `review`, `ship-gate`.
- `/cmo` command for system state.
- Decision guard: execution skills stop when a decision file is missing or the
  quarter has expired.
- Provenance header on every produced asset.
- No-new-claims rule between positioning.md and any draft.
- Ship gate with three tiers, automatic checks and a production throttle tied to
  weekly review capacity.
- Templates and a worked example for a mid-market B2B SaaS.
