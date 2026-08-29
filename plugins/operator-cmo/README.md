# Operator CMO

**An AI marketing team that has to show its plan.**

A Claude Code plugin: eight skills in three layers, built so that no asset can
be produced without naming the decision it came from.

[![Claude Code plugin](https://img.shields.io/badge/Claude%20Code-plugin-EBFF00?style=flat-square)](https://docs.claude.com/en/docs/claude-code/plugins)
[![License: MIT](https://img.shields.io/badge/license-MIT-black?style=flat-square)](LICENSE)

---

## Why this exists

In August 2026 [Ignacio Prieto](https://www.linkedin.com/posts/ignacioprietom_i-could-not-afford-a-cmo-so-i-built-one-share-7497741014326009857-7mlJ/)
posted that he could not afford a CMO, so he built one inside Claude: seven
modular skills, each a plain file, each owning a job that used to take a person.
It went wide, and the best comment under it was a question:

> "These skills are execution of a marketing plan. Who made the plan?"

That is the whole gap. Seven execution skills replace a marketing ops team, not
a CMO, because the job a CMO actually does is choosing: who we are for, what we
will not do, and what we stop when the number does not move. None of that is
execution, and none of it was in the stack.

The second criticism was just as sharp. If a human approves every output, and
the agent produces faster than the human reads, approval becomes the
constraint. You have not removed the bottleneck, you have moved it into a queue.

Operator CMO is the answer to both. The plan is a file. Execution skills refuse
to run without it. And the approval step is a tiered policy with a throughput
cap, not a promise to read everything.

Full write-up: [An AI CMO without a plan is just a very fast intern](https://wojciech.io/insights/ai-cmo-claude-skills-marketing-system/).

## The three layers

| Layer | Skill | What it owns |
|---|---|---|
| **Setup** | `start` | Guided first run: five steps, one question cluster at a time |
| **Decide** | `positioning` | ICP, the problem in the buyer's words, proof, offer, anti-goals |
| | `quarter` | Two or three bets, one metric each, a kill condition and a date |
| **Do** | `brief` | The gate: every request maps to a bet, or it is refused in writing |
| | `content` | Articles, landing copy, posts, with a claim pass and an anti-slop pass |
| | `outbound` | Lists and sequences that apply the ICP and disqualifiers literally |
| | `visibility` | Search rankings and answer-engine citations, treated as two jobs |
| **Learn** | `review` | The only skill allowed to edit a decision file, and only via a diff |
| **Policy** | `ship-gate` | Three tiers, automatic checks, and a hard cap on production |

## The mechanic

Three rules do most of the work.

**1. Execution stops when the decision is missing.** Every Do skill reads
`marketing/decisions/positioning.md` and `marketing/decisions/quarter.md` before
it produces anything. Missing file, expired quarter, no matching bet: it stops
and says which command unblocks it. It never infers a strategy from the repo and
carries on, because an invented ICP gets cited by every asset for a quarter.

**2. Every asset carries its provenance.**

```yaml
---
bet: B2
decision: positioning.md rev 2026-07-02
brief: marketing/briefs/2026-08-28-month-end-close.md
gate: B
claims_flagged: 0
---
```

An asset that cannot name the decision it came from is not publishable. That is
mechanical here, not aspirational.

**3. No new claims.** The brief copies allowed proof out of positioning.md.
A number, a customer name, a logo or a competitor comparison that is not already
evidenced in that file never reaches a draft. If the copy needs it, it gets
evidenced into positioning.md first, by a human, with a source and a date.

## The bottleneck answer

`ship-gate` sorts work into three tiers:

- **A: goes out.** Reversible, internal, makes no claims. No human step.
- **B: sampled.** One in N read in full. Two failures in a rolling twenty and
  the channel drops to C until a review clears it.
- **C: human reads every one.** Pricing, legal, named customers, first contact
  with a named account, paid spend, any unevidenced number.

Then the rule that actually prevents the queue: `quarter.md` states review
capacity per week, and `brief` counts the queue before accepting new work. Over
capacity, **production throttles**. It does not downgrade a tier and it does not
ship the overflow.

Throughput is what ships, not what gets generated. A stack producing 40 assets a
week into a 10-a-week review capacity has a throughput of 10 and a backlog of 30.

## Install

```bash
/plugin marketplace add wojciechluszczynski/operator-cmo
/plugin install operator-cmo@operator-cmo
```

Then, in the repo where your marketing lives, run one command:

```bash
/operator-cmo:start
```

That walks the whole setup in five steps, one question cluster at a time, and
leaves a workspace the other skills will accept. Twenty to forty minutes, most
of it spent answering questions about the business rather than waiting for
output. It ends by deliberately showing you a refusal, because that behaviour is
the product and it is better seen once than explained twice.

If you would rather drive it yourself:

```bash
/operator-cmo:positioning     # the decision file everything else reads
/operator-cmo:quarter         # two or three bets, with kill conditions
/operator-cmo:ship-gate       # what may go out, and how fast
/cmo                          # state of the system, any time
```

From there, every asset starts with `/operator-cmo:brief`.

## The workspace it builds

```
marketing/
├── decisions/
│   ├── positioning.md      # who we serve, what we refuse, what we can claim
│   └── quarter.md          # bets, metrics, kill conditions, review capacity
├── policy/
│   ├── ship-policy.md      # tiers, checks, capacity
│   ├── voice.md            # how it should sound
│   └── do-not-contact.md   # optional, filtered on every outbound run
├── briefs/                 # one per asset, or a written refusal
├── drafts/                 # produced, not yet through the gate
└── log/
    ├── results.md          # what actually happened, weekly
    └── decisions.md        # every change to a decision file, with a reason
```

Plain markdown in your repo. Diffable, reviewable, and portable to any tool that
reads files. There is no database and no hosted state.

A filled-in example lives in [`examples/seed-b2b-saas`](examples/seed-b2b-saas),
templates for every file in [`plugins/operator-cmo/templates`](plugins/operator-cmo/templates).

## It has opinions, and they are in a file

Two of the files here are not neutral scaffolding.

**`references/operator-playbook.md`** holds the positions the decide-layer
skills fall back on when an operator's answer is thin or they ask for a
recommendation: fit before behaviour in scoring, prefer the bet that leaves an
asset behind, one local reference before scaling spend in a new market, quarters
rather than sprints when IT sits on the buying committee, protect the pipeline
URLs before any replatform. Each rule links to the argument behind it. It is one
operator's view, written down so you can disagree with it in a diff rather than
in a meeting.

**`templates/voice-operator-preset.md`** is a real, filled-in voice file rather
than a blank one, with the AI-slop bans already in place: no em dashes, the full
banned-phrase list, headings that are statements rather than labels, no
consultant hedging. Copy it, keep the bans, and replace the "Words we own" and
"Registers" sections with yours.

If you want a different set of opinions, replace both files. Nothing else in the
plugin depends on their contents.

## Not using Claude Code

The substance is eight instruction files operating on a folder of markdown. It
runs in ChatGPT Projects, in another assistant, or on paper with no assistant at
all. [`PORTABLE.md`](PORTABLE.md) has the standing instruction block to paste,
and is honest about what you lose: the refusal behaviour survives, the
bookkeeping does not.

## What this does not do

- It does not send. No email, no publish, no ad spend. The last action is always
  a person's, on purpose.
- It does not replace a CMO. It removes the execution load around one, and it
  makes the strategy a reviewable artifact instead of a slide from March.
- It does not invent proof. If the only interesting number is unverified, the
  copy is duller and honest until somebody evidences it.
- It will not make a bad plan work. It will make a bad plan legible, which is
  usually the same week's problem.

## Credit

The seven-layer idea is [Ignacio Prieto's](https://www.linkedin.com/posts/ignacioprietom_i-could-not-afford-a-cmo-so-i-built-one-share-7497741014326009857-7mlJ/).
This is a different answer to the question his commenters asked, not a
replacement for his work.

Built by [Wojciech Łuszczyński](https://wojciech.io), GTM architect and growth
operator. If you want the reasoning rather than the repo, the article is
[here](https://wojciech.io/insights/ai-cmo-claude-skills-marketing-system/).

## Licence

MIT. Fork it, rename it, change the tiers. The point is that the decisions are
yours and written down, not that these particular eight skills are correct.
