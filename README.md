# Earn the Zero

A Claude Code skill that audits a plan, roadmap, backlog or repo for what stands between it and a 10x faster version, and which checks must exist before you go faster.

Based on Addy Osmani's essay [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420). The ladder, divide-by-30, the constraint piles, kill dates and IMPOSSIBLE.md are his. Companion to [Higher Power](https://github.com/b1rdmania/higher-power), which raises the ceiling on a task. This skill finds what stops you at the new height.

## Install

```bash
git clone https://github.com/b1rdmania/earn-the-zero ~/.claude/skills/earn-the-zero
```

## Usage

Point Claude Code at a plan or a repo:

```
earn the zero on this roadmap
divide by 30
what's in the way
what checks do we need before we go faster
```

## What it does

```mermaid
flowchart TD
    A[Plan, backlog or repo] -- git log, CI, PRs, issues, estimates --> B[Measure]
    B --> C[Place code, output and decisions on the 2x / 5x / 10x / 100x ladder]
    C --> D[Test each metric against past decisions]
    D --> E[Divide estimates by 30, sort what is in the way into four piles]
    E --> F[Checks for the next level, tests with kill dates, stop-doing list]
    F --> G[Signals and IMPOSSIBLE.md seed]
    G --> H[Fresh start: same goal, today's tools]
    H -- ranked report --> I[Audit]
```

- Measures reverts, PR size, merges before CI finished, self-merges, issue age and decisions waiting on a person
- Places code, output and decisions on the ladder separately, because they are often at different levels
- Sorts what is in the way into real constraints, inherited constraints, missing checks and waiting on a person
- Turns open debates into tests with a keep metric and a kill date
- Tracks revert rate, shelve rate, output rejection rate, time from evidence to decision and kills on time
- Lists failed agent tasks as an IMPOSSIBLE.md seed, to re-run on the next model
- Compares what exists with what a small team would build today for the same goal

## Example

[examples/sample-audit.md](examples/sample-audit.md) is a full audit of an invented project.

## What it doesn't do

- Does not invent numbers. A measurement it could not take is reported as a gap. A threshold it proposes is labelled "proposed".
- Does not build the checks. It names them, in order.
- Does not write to the repo. It writes IMPOSSIBLE.md only if you ask.
- Not for a single bug, a single file or creative work.

## Requirements

- `git` for repo history
- `gh`, authenticated, for PR and issue data (optional)

## License

MIT
