---
name: earn-the-zero
description: Audit a plan, roadmap, backlog, estimate or repo for what stands between it and a 10x faster version, and which checks must exist before going faster. Places code, output and decisions on a 2x/5x/10x/100x ladder, tests whether the metrics in use are valid, divides estimates by 30 and sorts what is in the way into four piles (real constraints, inherited constraints, missing checks, waiting on a person), turns debates into tests with kill dates, lists an IMPOSSIBLE.md seed, and ends with a fresh start (same goal, today's tools). Use when the user shares a plan, roadmap, backlog, sprint, project estimate or repo and asks "what's in the way", "divide by 30", "earn the zero", "plan audit", "how do we 10x this", "why is this taking so long", "what checks do we need", "impossible list", or when Higher Power's judge step lands on a plan. Not for a single bug, a single file, or creative work.
---

# Earn the Zero

Building is cheap now. What limits a plan is checking the work, deciding what ships, and killing what does not. Add a zero only as fast as the checks keep up.

Source: Addy Osmani, "Your Ambition is your Agent's Bottleneck" (Dec 2026). Higher Power raises the ceiling; this skill finds what stops you there.

## 1. Gather evidence

Read the plan itself, not a summary. Note the command or file behind every number.

- **Repo:** reverts (`git log -i --grep=revert`) and fix-of-fix commits; PR size, median and p90; merges before CI finished or with CI failing; share of PRs merged by their own author with no review; open-issue age and gaps between active days. Without `gh`, use `git` and the files, and name what that leaves out.
- **No repo:** the plan documents, task list, past results and decision history.
- **Always:** decisions waiting on a named person, and since when.

## 2. Place it on the ladder

| Level | Doing | Must change | Arrived when |
|---|---|---|---|
| 2x | Same work, faster | Tools | You trust the agent's diffs on well-defined tasks |
| 5x | Streams in parallel | Process | Work runs without waiting on a person; almost nothing reverted |
| 10x | Different things: next ten features, not three | Verification | Most changes merge without line-by-line review; output does not get worse |
| 100x | Different questions: twenty experiments, not one argument | Decisions | Experiments hit preset thresholds; nobody argues the result |

Place **code** (ships clean?), **output** (is it right?) and **decisions** (how fast evidence becomes a call) separately, with evidence for each. They are often at different levels. Most teams are at 2x and think they are at 10x.

## 3. Test the checks

Test each metric the plan relies on against the decider's past verdicts. If it does not predict what they kept and threw out, it is not a check yet. Machines gate function. Taste checks stay blind, small, and before merges that change what users get.

## 4. Divide by 30

Divide each estimate by 30. Ask what would have to be true to hit that date. Sort everything in the way:

| Pile | Sounds like | Do |
|---|---|---|
| Real constraint | "Legal has to review it." | Start today, in parallel. This is the plan. |
| Inherited constraint | "QA needs a week." "The agent said a week." | Sized for human typing. Name the ones to drop. |
| Missing check | "We wouldn't know if it worked." | The real ceiling. Build first. |
| Waiting on a person | An open decision with a name and an age. | List each with what it blocks. |

Give the honest date and what sets it. With no estimate, give no date: list what the date waits on.

## 5. Checks for the next zero

Only the next level. Name concrete checks from four layers: **automated rejection** (tests, evals, visual diffs, budgets), **safe exposure** (previews, flags, staged rollout, kill switch), **real signal** (telemetry you trust, a short loop to users), and **a spec written first** (what "good" means, agreed before building; the layer teams skip).

## 6. Sort the backlog

With one customer or no traffic, skip this step and the funnel in step 7. Say so in one line.

| | Easy to verify | Hard to verify |
|---|---|---|
| **Low risk** | Batch it: agents build, checks gate, ship behind flags | Ship to a cohort, watch, keep or roll back |
| **High risk** | Agents build; a person reviews the evidence | Human time goes here: pricing, core UX, trust |

## 7. Tests, not debates

Turn each argued decision into its cheapest test. With traffic, run a funnel: 10 prototypes, a day of dogfooding, 5 users each, a small cohort for the last 2 or 3, A/B the winner. Before launch, write the keep metric, the kill date (kill by default) and the blast radius. Code is cheap; promises are not.

## 8. Stop doing

Steps that exist because building was slow, features nobody would miss, decisions held for a meeting. What you choose not to build is the product.

## 9. Signals

| Signal | Measures | Why |
|---|---|---|
| Revert rate | Verification | First warning when a zero outruns its checks. Read it beside the self-merge and merged-before-CI shares. |
| Shelve rate | Verification | Changes built behind a switch and never turned on. Off-switches keep revert rate at zero. |
| Output bisect | Output | Score the output at each accepted change. A slow slide hides in a flat revert rate. |
| Output rejection | Output | Red-team kills, customer rejects, eval failures. Clean code can ship wrong answers. |
| Evidence to decision | Decisions | Days from result to call. |
| Kills on time | Decisions | Share of experiments past their threshold that were killed by the kill date. |

## 10. IMPOSSIBLE.md

List what the agent tried and failed at: task, prompt, context, the check that failed. Re-run it on each new model with a better input and a better check. Write the file to the repo only if asked.

## 11. Fresh start

Define production in one line: who gets what, and what "working" means. Then ask what a small team starting today would build, would not build, and would test from day one. For a product with customers: a two-person AI-native startup going after them, and what of that we could build in two weeks. Compare with what exists: keep, drop, move to now. If the method is the product, say so.

## Output

Re-run the commands behind the three numbers the findings rest on. Then write one page, sections in step order: ladder, checks, /30 plan, next checks, backlog, tests, stop doing, signals, IMPOSSIBLE.md, fresh start. Source beside every number. Plain English. If an `ink-sketch` skill is installed and a figure is asked for, draw one idea.

## Rules

- No invented numbers. A measurement not taken is a gap. A proposed threshold is labelled "proposed".
- Do not water the answer down to fit the current pace.
- You can skip levels. You cannot skip the checks.
