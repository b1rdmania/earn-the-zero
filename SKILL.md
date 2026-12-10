---
name: earn-the-zero
description: Audit a plan, roadmap, backlog, estimate or repo for what stands between it and a 10x faster version, and which checks must exist before going faster. Places code, output and decisions on a 2x/5x/10x/100x ladder, tests whether the metrics in use are valid, divides estimates by 30 and sorts what is in the way into four piles (real constraints, inherited constraints, missing checks, waiting on a person), turns debates into tests with kill dates, lists an IMPOSSIBLE.md seed, and ends with a fresh start (same goal, today's tools). Use when the user shares a plan, roadmap, backlog, sprint, project estimate or repo and asks "what's in the way", "divide by 30", "earn the zero", "plan audit", "how do we 10x this", "why is this taking so long", "what checks do we need", "impossible list", or when Higher Power's judge step lands on a plan. Not for a single bug, a single file, or creative work.
---

# Earn the Zero

Building is cheap now. What limits a plan is checking the work, deciding what ships, and killing what does not. Add a zero only as fast as the checks keep up.

Around 1900, factories swapped the steam engine for an electric motor and kept the old line shafts, belts and floors. Productivity barely moved. The owners were not stupid: the old plant still worked, and rebuilding cost a fortune. It moved in the 1920s, when factories were rebuilt around the motor: one per machine, one storey, laid out for the work. Paul David used the story in 1990 to explain why computers were not showing up in productivity figures. Trying a new layout now costs an afternoon, not a factory. An agent bolted onto a plan made for slow building is the motor on the old shaft. Astro Teller says a 10x gain is often easier than 10%, because 10% keeps the old frame and 10x forces a new one.

Source: Addy Osmani, "Your Ambition is your Agent's Bottleneck" (Dec 2026). Higher Power raises the ceiling; this skill finds what stops you there.

## 1. Gather evidence

Read the plan itself, not a summary. Note the command or file behind every number.

- **Repo:** reverts (`git log -i --grep=revert`) and fix-of-fix commits; PR size, median and p90; merges before CI finished or with CI failing; share of PRs merged by their own author with no review; open-issue age and gaps between active days. Without `gh`, use `git` and the files, and name what that leaves out.
- **No repo:** the plan documents, task list, past results and decision history.
- **Always:** decisions waiting on a named person, and since when. Agent attempts that failed: closed PRs, dead branches, session notes. With one builder, record what replaces review. With no code, count rework for reverts and sign-off for merge.

## 2. Place it on the ladder

| Level | Doing | Must change | Arrived when |
|---|---|---|---|
| 2x | Same work, faster | Tools | You trust the agent's diffs on well-defined tasks |
| 5x | Streams in parallel | Process | Work runs without waiting on a person; almost nothing reverted |
| 10x | Different things: next ten features, not three | Verification | Most changes merge without line-by-line review; output does not get worse |
| 100x | Different questions: twenty experiments, not one argument | Decisions | Experiments hit preset thresholds; nobody argues the result |

Place **code** (ships clean?), **output** (is it right?) and **decisions** (how fast evidence becomes a call) separately, with evidence for each. They are often at different levels. For output, ask: of the last 50 agent-built changes, how many would you ship today and stand behind? If the evidence shows 2x where the team claims 10x, say so.

## 3. Test the checks

Test each metric the plan relies on against the past verdicts of whoever decides what ships. If it does not predict what they kept and threw out, it is not a check yet. Automated checks decide whether it works. A person decides whether it is good: on a small sample, without knowing which version is which, before any merge that changes what users get.

## 4. Divide by 30

Divide each estimate by 30. Ask what would have to be true to hit that date. Sort everything in the way:

| Pile | Sounds like | Do |
|---|---|---|
| Real constraint | "Legal has to review it." | Start today, in parallel. This is the plan. |
| Inherited constraint | "QA needs a week." "The agent said a week." | Sized for human typing. Name the ones to drop. |
| Missing check | "We wouldn't know if it worked." | The real ceiling. Build first. |
| Waiting on a person | An open decision with a name and an age. | List each with what it blocks. |

The Empire State Building went up in about thirteen months, several floors a week. Nobody worked superhumanly fast. Steel arrived when it was needed, parts came pre-cut, and no crew waited on another. Speed was a property of the plan, not of the people.

Also look for constraints agents do not fix: customer attention, the rest of the company still at 1x (support, docs, sales, legal), and parallel streams colliding.

Give the honest date and what sets it. With no estimate, give no date: list what the date waits on.

## 5. Checks for the next zero

Only the next level. For 5x: CI on every agent branch, a preview per change, small PRs, review from evidence. For 10x: evals, visual and contract tests, flags with staged rollout, written success criteria. For 100x: thresholds and kill dates set first, weekly decisions, kills as routine.

For each check, say what enforces it. A rule that someone must remember is not a check: name the script or gate that blocks. Then ask whether real results flow back into the tests. If live runs never become test cases, the checks go stale. Name concrete checks from four layers: **automated rejection** (tests, evals, visual diffs, budgets), **safe exposure** (previews, flags, staged rollout, kill switch), **real signal** (telemetry you trust, a short loop to users), and **a spec written first** (what "good" means, agreed before building; the layer teams skip).

## 6. Sort the backlog

With one customer or no traffic, skip this step and the funnel in step 7. Say so in one line.

| | Easy to verify | Hard to verify |
|---|---|---|
| **Low risk** | Batch it: agents build, checks gate, ship behind flags | Ship to a cohort, watch, keep or roll back |
| **High risk** | Agents build; a person reviews the evidence | Human time goes here: pricing, core UX, trust |

## 7. Tests, not debates

Ronny Kohavi ran personalisation at Amazon and later the experimentation platform at Microsoft. He reports that more than half the changes Amazon tested did not move their metric, and those had already passed prioritisation. Booking.com runs over a thousand tests at once. When a build takes less time than the meeting about it, build it.

Turn each argued decision into its cheapest test. With traffic, run a funnel: 10 prototypes, a day of dogfooding, 5 users each, a small cohort for the last 2 or 3, A/B the winner. Before launch, write the keep metric, the kill date (kill by default) and the blast radius. Cheap to build is not cheap to maintain: every kept feature adds support, docs and security exposure.

## 8. Stop doing

Steps that exist because building was slow, features nobody would miss, decisions held for a meeting, and features kept only because they were cheap to build.

## 9. Signals

| Signal | Measures | Why |
|---|---|---|
| Revert rate | Verification | First warning when a zero outruns its checks. If it climbs, go back a level. Read it beside the self-merge and merged-before-CI shares. |
| Shelve rate | Decisions | Changes built behind a switch and never turned on. Off-switches keep revert rate at zero. |
| Output bisect | Output | Score the output at each accepted change. A slow slide hides in a flat revert rate. |
| Output rejection | Output | Red-team kills, customer rejects, eval failures. Clean code can ship wrong answers. Set a threshold and a date to hit it. |
| Evidence to decision | Decisions | Days from result to call. |
| Kills on time | Decisions | Share of experiments past their threshold that were killed by the kill date. |

## 10. IMPOSSIBLE.md

List what the agent tried and failed at: task, prompt, context, the check that failed. Re-run it on each new model with a better input and a better check. Write the file to the repo only if asked.

## 11. Fresh start

In 1985 Intel's memory business was dying. Andy Grove asked Gordon Moore what a new CEO would do if the board fired them both. Moore said: get out of memories. Grove said: why don't we walk out the door, come back in, and do it ourselves? Intel became a microprocessor company.

Define production in one line: who gets what, and what "working" means. Then ask what a small team starting today would build, would not build, and would test from day one. For a product with customers: a two-person AI-native startup going after them, and what of that we could build in two weeks. Look at customer workarounds (the weekly CSV export, the manual copy between tools): each is a product someone needed. Compare with what exists: keep, drop, move to now. If the method is the product, say so.

## Output

Re-run the commands behind the three numbers the findings rest on. Open with three lines: the level now, the one thing that stops the next zero, and the first check to build. If the fresh start differs from the plan, say so in line four. Then the sections in step order, one line each where there is little to say: ladder, checks, /30 plan, next checks, backlog, tests, stop doing, signals, IMPOSSIBLE.md, fresh start. Source beside every number. Plain English. If an `ink-sketch` skill is installed and a figure is asked for, draw one idea.

## Rules

- No invented numbers. A measurement not taken is a gap. A proposed threshold is labelled "proposed".
- Do not water the answer down to fit the current pace.
- You can skip levels. You cannot skip the checks.
