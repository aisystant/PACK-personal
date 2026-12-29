---
id: PD.METHOD.023
type: domain-entity
subtype: method
status: active
name: Weekly Identification and Removal of a Stream Bottleneck
aliases:
- Managing Three Creator Streams
- 'Three streams: what flows and where it gets blocked'
summary: Once a week, the person checks energy, a resource for both streams, by comparing
  the week's Physical Condition Check results with their baseline. If energy is adequate,
  they use their records to find one bottleneck in either the work product stream
  or the internal information stream, which has a learning track and a memory track.
  They set one rule for the week with an acceptance unit, adjust everything else to
  support it, and add one method to elevate the constraint. At the end of the week,
  they count the units that met the acceptance criteria and start again
catalog_code: not set
created: 2026-05-04
last_updated: 2026-12-16
epistemic_stage: hypothesis
related:
  uses:
  - PD.METHOD.088
  - PD.METHOD.001
  - PD.METHOD.072
  - PD.METHOD.012
  - PD.FORM.046
  follows:
  - PD.METHOD.088
  precedes:
  - PD.METHOD.022
  requires_role:
  - PD.ROLE.001
  prevents:
  - PD.FAIL.058
  - PD.FAIL.062
  see_also:
  - PD.METHOD.074
  - PD.METHOD.019
  - PD.METHOD.003
  - PD.METHOD.006
  - PD.METHOD.007
  - PD.METHOD.042
  - PD.METHOD.020
  - PD.FORM.038
  - PD.FORM.003
tags:
- bottleneck
- theory of constraints
- work products
- internal information
- energy
- week
- acceptance facts
---

# Weekly Identification and Removal of a Stream Bottleneck (PD.METHOD.023)

> The title is provisional. The previous title is Managing Three Creator Streams. Source: the pack author's club post, "Three Streams: What Flows and Where Is the Bottleneck?" (systemsworld.club/t/31419), revision of 27 July 2026.

## What this method is


Once a week, look at your life as a system that things flow through. Find one place where the flow slows down and address it with one rule. Check your energy first. Then use your records to pick one bottleneck in one of the two streams. Set one rule for the week and count how many units meet its acceptance criteria by the end of the week.

There are two streams. Energy is a resource for both (see [PD.FORM.046](../02-domain-entities/formalizations/PD.FORM.046-three-flows-of-creator.md) for details):

| What you observe | What flows | Acceptance unit | Sign of a bottleneck |
|---|---|---|---|
| Work product stream (formerly the creator stream) | Results that others accept: seeds, publications, reports | A seed or publication that meets a checklist for structure, key points, an example, and a deadline. For work products with completion criteria, see [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) | You start a lot but deliver little: too much is in progress, there are no explicit acceptance criteria, or you keep saying, "Just a little more polish" |
| Internal information, learning track (formerly the cognitive stream) | Incoming knowledge → diagrams and definitions → skills | One version of a diagram or text on the topic, with an explanation of what changed and why, plus one or two examples of how to apply it (once a month) | You read a lot, but the ideas remain fuzzy |
| Internal information, memory track (formerly the experience stream) | Events → impressions → memories | A weekly review of events with 3–5 photos and brief takeaways | You cannot remember what you did during the week, and life feels dull |
| Energy: a resource, not a stream | Sleep, nutrition, movement, recovery | No work product. Check whether you follow the recovery rule using the weekly comparison in [PD.METHOD.088](PD.METHOD.088-physical-layer-check.md) | The weekly comparison in PD.METHOD.088 shows a decline |

The pack author writes about energy: "It fuels the other two streams. It is not a third stream of the same kind." The post explains why energy comes first: "If the tank is empty, there is no point fixing the pipe for tasks or the pipe for knowledge. Water will not flow either way" (revision of 27 July 2026). Your state is not a stream. Track energy using the records from PD.METHOD.088 and the state scale ([PD.FORM.038](../02-domain-entities/formalizations/PD.FORM.038-productive-state-scale.md)).

The key distinction: address one constraint per week. Improving what is not constrained does not improve the week's results.

This method is **not**:
- A monthly map of all aspects of your situation. Use Self-Diagnostics by Map ([PD.METHOD.074](PD.METHOD.074-self-diagnostics-by-map.md)) for that.
- A Physical Condition Check ([PD.METHOD.088](PD.METHOD.088-physical-layer-check.md)). Its weekly result is an input to the first step, not the method itself.
- Time management or task prioritization. Time records are just one source of evidence for a bottleneck.

## When to apply it


- Work is in progress, but you deliver few results over the week.
- You read a lot, but the ideas remain fuzzy.
- You cannot remember what you did during the week. The days blur together.
- You feel chronically tired even though your workload has not increased. In this case, stop at the first step and focus on recovery.
- You are in phase S2 of the program, in the "Workload and Recovery" topic, or in phase S3, in the "Main Constraint" phase.

## When not to apply it


- You have no records: no Time Accounting ([PD.METHOD.001](PD.METHOD.001-time-accounting.md)), no physical condition logs (PD.METHOD.088), and no list of tasks in progress. Without records, you can only guess at the bottleneck. Start keeping records first.
- You need to assess your overall situation and choose the main constraint for the month. Use Self-Diagnostics by Map (PD.METHOD.074).
- You need to decide what work to take on today. Use the morning assessment in State Management ([PD.METHOD.022](PD.METHOD.022-state-management.md)).
- You face an acute crisis, illness, or bereavement. Focus on recovery and seek professional support before looking for a bottleneck.

## Steps


The cycle lasts one week. The pack author describes it this way: "Check the tank first: are you following a simple recovery rule? If so, choose one bottleneck in one of the two streams and exploit it by setting one rule and counting the units that meet its acceptance criteria […] Subordinate everything else to the rule: adjust your schedule, cut what you do not need, and protect your attention. Elevate the constraint by adding one method […] After a week, return to the first step and look for the next bottleneck" (post, revision of 27 July 2026).

| Step | What you do | How you know the step is complete |
|---|---|---|
| 1. Check the tank | Compare the week's sleep, nutrition, movement, and energy with your baseline using step 4 of [PD.METHOD.088](PD.METHOD.088-physical-layer-check.md). Use the baseline and thresholds from that method, including its eight-hour sleep threshold. If the records show a decline, spend the week on recovery using step 6 of PD.METHOD.088 and State Management ([PD.METHOD.022](PD.METHOD.022-state-management.md)). Do not choose a stream. The cycle ends here. If you have too few entries for the week, collect more before concluding that the tank is fine | You record "tank is fine" or "decline in …" with the date |
| 2. Find the bottleneck | If the tank is fine, look for the signs in the table above. Use Time Accounting (PD.METHOD.001) and your task list to see what you started and finished. Use reading notes to see what you read and what you turned into a result. Use Day Rhythm ([PD.METHOD.012](PD.METHOD.012-day-rhythm.md)) records from the end of each day to see what happened during the week. Choose one stream or track with a sign you can point to in the records. If you find two signs, choose the stream or track with fewer accepted units last week, not the one with the larger backlog. Unfinished tasks, unread material, and days do not share a unit | You record the chosen stream or track, the sign of the bottleneck, and the entry that shows it |
| 3. Exploit the constraint | Set one rule for the week with a countable target in that stream's acceptance unit: "two seeds by Friday," "one version of the diagram by the last day of the month," or "one weekly review of events with photos." Write the rule down before the week starts | Before the week starts, you record a rule with an acceptance unit, a target count, and a deadline |
| 4. Subordinate everything else | Adjust your schedule, decide what to cut, and protect your attention. For work products, review tasks in progress and record which ones to finish or defer | You record at least one thing you cut or defer to support the rule |
| 5. Elevate the constraint | Add one method from the list below, such as a seed template, slow reading with notes and an example, or an evening review | You name one method that you add |
| 6. Count and start again | At the end of the week, count the units that meet the rule's acceptance criteria and return to step 1. If you meet the rule, look for the next bottleneck. If there is no improvement, keep the same stream for the next week and refine the rule or the method you use to elevate the constraint | You record the number of accepted units and your decision for the next week |

### Measures for step 5


These are options, not steps. Choose one measure for the week. The example numbers are starting points, not validated norms.

| Where the bottleneck is | Measures |
|---|---|
| Work products | Limit work in progress: do not start a new task while the number of tasks in progress exceeds your limit (for example, 5–7). Review work in progress each week and decide what to finish or defer. Use Work Product per Task ([PD.METHOD.072](PD.METHOD.072-work-product-per-task.md)) to set a completion criterion for each task. Use a seed template or the Creative Pipeline ([PD.METHOD.019](PD.METHOD.019-creative-pipeline.md)) |
| Learning track | Turn each item you read into a written result, for example, at a one-to-one ratio. Read slowly by chapter and take notes in your own words using Systematic Slow Reading ([PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md)). Process incoming material through the Creative Pipeline (PD.METHOD.019). Subscribe to fewer sources and be more selective. Update a diagram monthly and note what changed and why, with examples |
| Memory track | By evening, write two or three lines about a significant event. Plan one or two small, meaningful events for the week, such as taking a new route, meeting someone, or trying a small experiment. Set aside one evening a week for a review with photos and takeaways. Use Leisure Organization ([PD.METHOD.006](PD.METHOD.006-leisure-organization.md)) and Environment Formation ([PD.METHOD.007](PD.METHOD.007-environment-formation.md)) |
| Empty tank (step 1) | Respond to the decline using PD.METHOD.088 and State Management (PD.METHOD.022). Reduce the load on both streams for the week. Do not compensate for fatigue by working longer hours. If you keep circling back to anxious thoughts, use the Stop Cycle for Anxious Thoughts ([PD.METHOD.042](PD.METHOD.042-stop-cycle.md)): pause briefly to breathe, write down one next step, and set aside a later time to revisit the worry |

## Result and how to check it


**Result:** A record of the weekly cycle. It includes the tank check result; the chosen stream or track and the entry that shows the bottleneck; one rule with an acceptance unit, a target count, and a deadline; what you cut to support the rule; the method you add; the number of accepted units at the end of the week; and your decision for next week. Keep this record with your other records in a notebook, spreadsheet, or AI environment.

**How to check the result:** Check that the rule is in the record before the week starts and that the count appears at the end. Check that the choice of stream comes from a recorded sign, not a hunch. If the tank check shows a decline, check that you do not choose a stream. The check confirms that the entries exist. You are responsible for the count.

**Sign of first use.** You have one weekly record that names the stream and one rule before the week starts and gives the number of accepted units at the end. A record without a rule or a count does not qualify.

## The person and the AI environment


You choose the stream, the rule, and what to do next week. The AI environment can gather facts from your time records, physical condition logs, and list of tasks in progress. It can ask the questions in step 2, remind you of the rule during the week, and count accepted units. It can keep the records so you start the next week with the previous week's entry. It does not choose the stream or the rule for you. You can use the method without an AI environment, in a notebook or spreadsheet. You do not need a mentor.

## Place in the program


The learner ([PD.ROLE.001](../02-domain-entities/roles/PD.ROLE.001-learner.md)) uses this method in phase S2, topic 5, "Workload and Recovery." The learner runs a recovery experiment and asks, "What do I change, and what do I measure?" This method gives that experiment a weekly routine: set one rule and count the accepted units. In phase S3, in the "Main Constraint" phase of the "Personal Environment Architecture" block, the learner applies the same routine to their own environment: find the constraint, exploit it, subordinate everything else, and elevate it. Prerequisites from phases S0–S1 include Time Accounting (PD.METHOD.001), Work Product per Task (PD.METHOD.072), Day Rhythm (PD.METHOD.012), and the sleep and nutrition logs used in PD.METHOD.088.

## Related methods


| Method | Relationship |
|---|---|
| [PD.METHOD.088](PD.METHOD.088-physical-layer-check.md) Physical Condition Check | Before: use the weekly comparison with the baseline to check the tank in step 1 |
| [PD.METHOD.022](PD.METHOD.022-state-management.md) State Management | After: use it if the tank is empty |
| [PD.METHOD.001](PD.METHOD.001-time-accounting.md) Time Accounting | Input: records of what you start and finish |
| [PD.METHOD.072](PD.METHOD.072-work-product-per-task.md) Work Product per Task | Input: defines the acceptance unit for the work product stream |
| [PD.METHOD.012](PD.METHOD.012-day-rhythm.md) Day Rhythm | Input: records from the end of each day show what happens during the week |
| [PD.METHOD.019](PD.METHOD.019-creative-pipeline.md) Creative Pipeline, [PD.METHOD.003](PD.METHOD.003-systematic-slow-reading.md) Systematic Slow Reading | Step 5 measures for work products and the learning track |
| [PD.METHOD.006](PD.METHOD.006-leisure-organization.md) Leisure Organization, [PD.METHOD.007](PD.METHOD.007-environment-formation.md) Environment Formation | Step 5 measures for the memory track |
| [PD.METHOD.042](PD.METHOD.042-stop-cycle.md) Stop Cycle for Anxious Thoughts | A measure for recurring anxious thoughts |
| [PD.METHOD.074](PD.METHOD.074-self-diagnostics-by-map.md) Self-Diagnostics by Map | Related method: map your situation across several dimensions once a month. Use this weekly cycle to test the main constraint that PD.METHOD.074 identifies |
| [PD.METHOD.020](PD.METHOD.020-hygienic-minimum.md) Checking the Hygiene Minimum | Related method: check six program outcomes each week. The "Balance and Resources" outcome uses the same records from PD.METHOD.088 |

The method addresses two failure modes: the No-Time Thinking Bug ([PD.FAIL.058](../05-failure-modes/PD.FAIL.058-no-time-thinking-bug.md)), which constrains the work product stream, and Entropy Capitulation ([PD.FAIL.062](../05-failure-modes/PD.FAIL.062-entropy-capitulation.md)), which the method counters with a weekly cycle instead of a one-off heroic effort.

## Forces


| Force | Tension |
|---|---|
| Addressing one bottleneck ↔ feeling that everything else is on hold | The method leaves unconstrained areas alone, but you notice problems there too and want to intervene |
| Speed of choice ↔ reliability of records | It is tempting to choose a stream quickly based on a hunch. Without records, the choice rests on self-report alone, so step 2 requires a sign you can point to in a record |
| Weekly cycle ↔ slower tracks | The cycle lasts a week, but the learning track has a monthly acceptance unit. Set a weekly rule that moves you toward the monthly version |

## Distortions


| Distortion | What goes wrong |
|---|---|
| Treating the bottleneck as a list of unfinished tasks | You stop asking what restricts the flow and start asking what you cannot get done. Step 3 turns into a task plan |
| Choosing what is easiest to measure rather than what is most constrained | You are used to counting work products but not to tracking the memory track or energy. You gravitate toward the stream for which you already have data |
| Skipping the tank check | Checking the tank feels unnecessary when everything seems fine. You skip step 1 and commit to a weekly rule even though you have no energy for it |

## Typical failure modes


| Failure mode | Description |
|---|---|
| Everything at once | "I want to read more, get more done, and feel better": three rules instead of one |
| Forcing it | You "just work longer" when the tank is empty, which makes the constraint worse |
| No count | You set the rule but do not count accepted units at the end of the week. The next choice rests on a hunch again |
| Switching before counting | You pick a new stream before counting the week's accepted units for the current one |

## Basis and status


**Status:** Active (`active`). The pack author confirmed the text on 16 December 2026.

**Basis:**
- The pack author's club post, "Three Streams: What Flows and Where Is the Bottleneck?", systemsworld.club/t/31419. The first version appeared on 6 October 2025. This method draws on the revision of 27 July 2026. The pack author decided to treat energy as a resource and check it first.
- Eli Goldratt's theory of constraints, presented in *The Goal* (1984). The pack author uses part of the methodology: "We take only this framework: look at what flows, where the bottleneck is, and what can elevate the constraint. We apply it to our own lives, not to a factory" (post, revision of 27 July 2026).
- The pack author's guides in the learning management system do not include the method. A related footnote recommends choosing leisure practices "based on the principles of Goldratt's theory of constraints" (*Self-Development Methods*, section 6).
- Method author: the pack author.

**Differences from the post and assumptions:**
- Applying the theory of constraints to personal life is the pack author's hypothesis. The streams have no common unit: seeds, diagram versions, and weekly reviews are not comparable. This means you cannot identify the largest backlog across streams. Step 2 uses signs found in the records instead. The assumption that personal life has exactly one bottleneck at any given time remains untested.
- The method does not use the post's recovery rule of "at least seven hours of sleep on five days out of seven." On 16 December 2026, the pack author decided to use the eight-hour threshold in PD.METHOD.088 for the tank check.
- On 16 December 2026, the pack author confirmed the tie-break rule for two signs of a bottleneck (choose the stream or track with fewer accepted units), what to record at each step, and the completion criteria.
- The pack author observes that the internal information stream usually contains the bottleneck in the first complete cycle. This observation remains unverified. Phase S2 participant records provide a way to test it.

**Review criterion:** Review the selection rule and cycle length if eight weeks of phase S2 participant records show that the weekly rule does not increase the number of accepted units in the chosen stream, or that step 2 usually fails to find a recorded sign of a bottleneck.

---

> On 16 December 2026, the pack author confirmed that energy is a resource for both streams and that PD.METHOD.088 provides the first check. The pack author also confirmed the weekly cycle, its sequence of steps, and its use in phase S2, topic 5, and in the "Main Constraint" phase of S3. The method remains a hypothesis.
