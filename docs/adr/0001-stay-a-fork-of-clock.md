---
status: accepted (2026-12-26)
---

# Stay a fork kept close to Clock

Time is a fork of BlackyHawky's Clock. We keep it close to Clock and merge Clock's changes often,
instead of making Time a separate app that only takes ideas from Clock. Clock's maintainer and
users do the hardest part of a clock app for us: alarms that ring on every phone and every
Android version (458 commits in 2026, such as moving `TimerService` to `systemExempted` and giving
timers their own WakeLock). A separate Time would still be 86,000 lines of Java we didn't write,
so we'd carry Clock's upkeep without gaining the freedom to design it our way. And the step only
goes one way: we can stop merging any day, but once Time drifts far from Clock, cheap merges are
gone for good.

## Considered options

- **A separate app** that treats Clock's changes as inspiration, re-implements the ones we want,
  and never sends Clock a pull request. Rejected for the reasons above.
- **A fork that sends everything upstream.** Rejected: a feature in Clock has to meet Clock's
  standards (88 languages, a setting for each choice), which makes Edu's personal features heavier
  than they need to be, and the maintainer can turn them down, as with #631.

## Consequences

- A feature goes upstream only when it is general and touches code Clock changes often: once
  Clock owns that code, it stops causing us merge conflicts. Personal features stay in Time. The
  day-to-day rules are in `CLAUDE.md`.
- Time stays GPL-3.0 and credits Clock, because it is built on Clock's code. That matters only
  if Time is given to someone else.

## When to revisit

Make Time a separate app when merging Clock's changes keeps taking more than an hour, or when
Clock moves in a direction Edu doesn't want. Nothing is lost then except Clock's fixes from that
day on.
