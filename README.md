# Earn the Zero

A Claude Code skill that audits a plan, roadmap, backlog or repo. It finds what stands between the plan and a 10x faster version, and which checks must exist before you go faster.

Based on Addy Osmani's essay [Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420). The ladder, divide-by-30, the constraint piles, kill dates and IMPOSSIBLE.md are his. Companion to [Higher Power](https://github.com/b1rdmania/higher-power): Higher Power raises the ceiling, this skill finds what stops you once you are there.

## Install

```bash
git clone https://github.com/b1rdmania/earn-the-zero ~/.claude/skills/earn-the-zero
```

## Usage

Give Claude Code a plan or a repo and ask:

```
earn the zero on this roadmap
divide by 30
what's in the way
what checks do we need
```

The skill reads the real material first: git history, CI, PRs, issues, estimates. It reports only numbers it measured. A threshold it has to propose is labelled "proposed".

## What it writes

One page, in this order:

| Section | Content |
|---|---|
| Where you are | Code, output and decisions placed on the 2x / 5x / 10x / 100x ladder, each with evidence |
| Are the checks valid | Each metric tested against past decisions |
| The /30 plan | Every estimate divided by 30. What is in the way, in four piles: real constraints, inherited constraints, missing checks, waiting on a person |
| Checks to build first | Only the checks for the next level |
| Tests, not debates | Open decisions turned into tests, with a keep metric and a kill date |
| Stop doing | Steps that exist because building used to be slow |
| Signals | Revert rate, shelve rate, output rejection rate, time from evidence to decision, kills on time |
| IMPOSSIBLE.md | A seed list of what the agent tried and failed at, to re-run on the next model |
| Fresh start | What a small team would build today for the same goal, compared with what exists |

## Licence

MIT
