# Earn the Zero: Slotbook, Q1 roadmap

Invented project and figures. Slotbook is a web app that lets small shops book courier pick-up slots. Team: two engineers with agents, one product lead. Plan: the Q1 roadmap (12 items, estimated at one quarter).

- **Level now:** code at 5x, output and decisions at 2x.
- **What stops the next zero:** no test of booking rules. 22% of rule changes reach shops wrong.
- **First check to build:** replay 6 months of courier timetables against every rule change.
- **Fresh start:** a new team would not build themes. Drop roadmap item 9.

## 1. Where you are

| Layer | Level | Evidence |
|---|---|---|
| Code | 5x | 3 streams run in parallel. 2 reverts in 118 PRs (`git log -i --grep=revert`). Median PR 140 lines, p90 610 (`gh pr list --json additions,deletions`). |
| Output | 2x | 9 of the last 40 booking-rule changes were reported wrong by shops within a week (support tag `slot-wrong`, help desk export). No test covers booking rules end to end. |
| Decisions | 2x | Roadmap items wait a median 11 days for the product lead's sign-off (issue label history). Decisions happen at a weekly meeting. |

The code is ahead of the output. The team thinks it is at 10x. It is not.

## 2. Are the checks valid

The team gates on unit test coverage (84%). Coverage did not predict the 9 wrong booking rules: 7 of them were in files with over 90% coverage. Coverage is not a check of booking correctness yet.

## 3. The /30 plan

Old estimate: one quarter. Divided by 30: three days.

| Pile | Item | What to do |
|---|---|---|
| Real | The courier partner needs 10 working days' notice before an API change. | Send the notice today. |
| Inherited | Every roadmap item gets a written design doc and a review meeting. | Drop it for items under 200 lines. Prototype instead. |
| Inherited | "QA needs a week" before each release. | Replace with the check below. |
| Missing check | No end-to-end test of booking rules against real courier timetables. | Build first. |
| Waiting on a person | Pricing for the new "same-day" slot (product lead, open 19 days). Blocks 3 roadmap items. | Decide this week, or test it (section 6). |

Honest new date: about three weeks. The courier notice (10 days) and the booking-rule check set it, not the building.

## 4. Checks to build first

For 10x, the next level:

1. Booking-rule tests: replay 6 months of real courier timetables against every rule change. Block the merge on any changed slot.
2. Feature flag per roadmap item, with staged rollout to 5% of shops.
3. A one-page written spec of a correct booking, agreed before the next rule change.

## 5. Backlog

| | Easy to verify | Hard to verify |
|---|---|---|
| **Low risk** | 5 items: copy fixes, slot-list sorting, CSV export. Batch them this week. | Item 4 (new onboarding emails): 10% of new shops, watch for 2 weeks. |
| **High risk** | Item 2 (courier API v2): build, review the replay-test results. | Item 1 (same-day pricing): human time. See section 6. |

## 6. Tests, not debates

The same-day pricing debate becomes a test. Show 3 prices to 3 cohorts of shops for 2 weeks.

- Keep metric: 10% of shops that see it book same-day at least once (proposed).
- Kill date: 2 weeks after launch. Kill by default.
- Blast radius: flag, 15% of shops, labelled "trial".

## 7. Stop doing

- The weekly roadmap meeting for items under 200 lines.
- The "QA week" before each release, once the booking-rule tests exist.
- Roadmap item 9 (custom shop themes). Two requests in a year.

## 8. Signals

| Signal | Now | Source |
|---|---|---|
| Revert rate | 1.7% (2 of 118) | `git log` |
| Self-merged, no review | 64% | `gh pr list --json mergedBy,reviews` |
| Merged before CI finished | Gap: not measured | CI logs older than 30 days are deleted |
| Output rejection | 22% (9 of 40 rule changes) | help desk export |
| Output bisect | Gap: no stored score per release yet. Add one with the replay test. | |
| Shelve rate | 4 of 11 flags never turned on (36%) | flag service export |
| Evidence to decision | median 11 days | issue label history |
| Experiments killed on time | Gap: no experiments run yet | |

## 9. IMPOSSIBLE.md seed

| Task | What failed | Check that failed |
|---|---|---|
| Agent writes booking rules for bank holidays from the courier PDF | Wrong slots on 2 of 8 holidays | Shop reports, no test |
| Agent migrates slot storage to time zones | Stopped half way, tests too slow to run | CI timeout at 30 min |

Re-run both on the next model, with the timetable replay test as the check.

## 10. Fresh start

Production: a shop books a courier slot in under a minute, and the slot is always one the courier honours.

A two-person team starting today would build only the booking rules and the courier sync, with the timetable replay test from day one. It would not build themes, a custom calendar or its own notifications. Slotbook has all three.

Keep: the courier sync. Drop: themes. Move to now: the replay test.
