---
name: earn-the-zero
description: Audit a plan, roadmap, backlog, estimate or repo for what really stands between it and a 10x faster version, and which checks must exist before going faster. Places code, output and decisions on a 2x/5x/10x/100x ladder, tests whether the metrics in use are valid, divides estimates by 30 and sorts what is in the way into four piles (real constraints, inherited constraints, missing checks, waiting on a person), turns debates into tests with kill dates, seeds an IMPOSSIBLE.md, and ends with a fresh start (same goal, today's tools). Use when the user shares a plan, roadmap, backlog, sprint, project estimate or repo and asks "what's in the way", "divide by 30", "earn the zero", "plan audit", "how do we 10x this", "why is this taking so long", "what checks do we need", "impossible list", or when Higher Power's judge step lands on a plan. Not for a single bug, a single file, or creative work.
---

# Earn the Zero

Source: Addy Osmani, "Your Ambition is your Agent's Bottleneck" (Dec 2026). Higher Power raises the ceiling. This skill finds what stops you once you are up there.

The rule: building is cheap now. What limits a plan is checking the work, deciding what ships, and killing what does not. Add zeros only as fast as the checks keep up.

## 1. Read the real thing

Get the plan itself, not a summary of it.

- **With a repo**, measure:
  - reverts (`git log -i --grep=revert`) and fix-of-fix commits (a one-line fix straight after a failed CI)
  - PR size, median and p90, against any size rule the repo sets
  - merge time against CI finish time, and merges with failing CI
  - who merges: the share of PRs merged by their own author with no review
  - age of open issues, time from open to close, and gaps between active days
- **Without a repo**, the evidence is the plan documents, the issue or task list, past results and the decision history.
- **Always**: list decisions waiting on a named person, and since when.

If `gh` is not available, use `git` and the files alone, and say which measurements that leaves out.

Write down the command or file behind each number as you go.

## 2. Place it on the ladder

| Level | What you are doing | What has to change | Arrived when |
|---|---|---|---|
| 2x | Same work, faster | Tools | You trust the agent's diffs on well-defined tasks |
| 5x | Several streams in parallel | Process | Work runs without waiting on a person, almost nothing reverted |
| 10x | Different things: next ten features, not next three | Verification | Most changes merge without line-by-line review, the output does not get worse |
| 100x | Different questions: twenty experiments, not one argument | Decisions | Experiments hit preset thresholds and nobody argues the result |

Place three things separately, because they are often at different levels: the **code** (does it ship clean), the **output** (is what it produces right), and the **decisions** (how fast evidence becomes a call). Give evidence for each. Most teams are at 2x and think they are at 10x. Say so if true.

## 3. Test the checks

For each metric the plan relies on, test it against the decider's past verdicts. Does it predict what they kept and threw out? If not, it is not a check yet. Let machines gate function (clarity, errors, tests). Keep taste checks blind, small, and only before a merge that changes what users get.

## 4. Divide by 30

Take each estimate and divide by 30. A quarter becomes three days. Ask: what would have to be true to hit that? List everything in the way, then sort it into four piles.

| Pile | Sounds like | What to do |
|---|---|---|
| Real constraints | "Legal has to review it." "Customers need two weeks' notice." | The actual plan. Start them today, in parallel, before anything is built. |
| Inherited constraints | "We always do a design review first." "QA needs a week." "The agent said a week." | Sized for human typing speed. Question each one. Name the ones to drop. |
| Missing checks | "We wouldn't know if it worked." "Nobody could review that much in a day." | The real ceiling. Build these first. |
| Waiting on a person | An open decision with a name and an age. | Often the biggest pile for a solo builder. List each with what it blocks. |

Give the honest new date. It is usually between the /30 date and the old one, and now you know why. If the plan has no estimates, give no date: list the decisions and checks the date waits on.

## 5. Checks to build before the next zero

Only for the next level, not all of them. Pick from these four layers and name the concrete check:

- **Automated rejection:** tests, evals, types, visual diffs, performance budgets, contract tests.
- **Safe exposure:** preview per change, feature flags, staged rollout, kill switch.
- **Real signal:** telemetry you trust, a short loop to real users.
- **A spec written first:** what "good" means, agreed before anything is built. Teams skip this one most.

## 6. Sort the backlog

With one customer or no traffic, skip this step and the funnel in step 7. Say so in one line.

Sort by risk and by how easy the item is to verify.

| | Easy to verify | Hard to verify |
|---|---|---|
| **Low risk** | Batch it. Agents build, checks gate, ship behind flags. No meetings. | Ship small to a cohort, watch, keep or roll back. |
| **High risk** | Agents build, a person reviews the evidence (tests, shadow runs, metrics). | Pricing, core UX, anything people trust you with. Human time goes here. |

## 7. Tests, not debates

For each open decision being argued, name the cheapest test that settles it. Funnel: build about 10 real prototypes, dogfood for a day, 5 users each on what survives, fake door or small cohort for the last 2 or 3, A/B the winner. For anything built to learn, write before launch:

- the keep metric ("15% of requesters use it weekly after 30 days")
- the kill date, and kill by default
- the blast radius (flag, cohort, labelled experimental)

Code is cheap. Promises are not. Every kept feature is support, docs and security exposure.

## 8. Stop doing

List what the plan should stop: steps that existed because building was slow, features nobody would miss, decisions held for a quarterly meeting. The stuff you choose not to build is the product.

## 9. Signals

One per constraint.

- **Verify:** revert rate. If it climbs after adding a zero, go back a level and build the skipped checks. Revert rate means little when nobody reviews merges, so report the self-merge and merged-before-CI shares from step 1 beside it.
- **Shelve rate:** changes built behind a switch and never turned on. When work ships as off-switches, revert rate is always zero and tells you nothing.
- **Bisect the output:** score the output at each accepted change, not only the latest. A slow slide is invisible in a flat revert rate.
- **Output:** rejection rate of what the work produces: red-team kills, customer rejects, eval failures. Clean code can ship wrong answers.
- **Decide:** time from evidence to decision.
- **Kill:** share of experiments past their threshold that were killed on time.

## 10. IMPOSSIBLE.md

Put an IMPOSSIBLE.md seed in the report: what the agent tried and failed at, each with task, prompt, context and the check that failed. Write the file to the repo only if the user asks. Re-run it when a new model ships, with a better input and a better check. Many impossible things were underspecified.

## 11. Fresh start

Same goal, today's tools. Define production first, in one line: who gets what, where, and what "working" means. Then: what would a small team starting today build, what would it not build, and what is its test harness on day one? For a product with customers, frame it as a two-person AI-native startup going after them: what do users put up with today that it would remove, and which of those could we build in two weeks?

Compare with what exists: keep, drop, move to now. Sometimes the answer is that the method is the product. Say so when it is.

## Before you write

Re-run the commands behind the three numbers the findings rest on. Fix any that changed.

## Output

One page, with these sections in order:

1. Where you are: code, output and decisions on the ladder, with evidence
2. Are the checks valid
3. The /30 plan: four piles, and the honest date or what it waits on
4. Checks to build first
5. Tests, not debates
6. Stop doing
7. Signals
8. IMPOSSIBLE.md seed
9. Fresh start

Put the source (command or file) beside each number. Plain English, short sentences. If an `ink-sketch` skill is installed and the user asks for a figure, draw one idea with it.

## Rules

- No invented numbers. A measurement you could not take is a gap to report, not a figure to guess. A threshold you had to propose is labelled "proposed".
- Do not water the answer down to fit the current pace.
- You can skip rungs. You cannot skip the checks.
- Speed is not the point. It gets evidence sooner, so keep-or-kill comes sooner.
