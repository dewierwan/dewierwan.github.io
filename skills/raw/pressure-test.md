---
name: pressure-test
description: Finds weak points in a strategic idea before you commit: steelman, evidence-tested assumptions, pre-mortem, and verdict. Use when you say pressure-test this, stress-test this, or am I wrong.
---

# Pressure-test an idea

Use this workflow when a decision-maker is leaning toward a strategic direction and needs an honest challenge before committing. It tests a leading option; it does not generate a broad option set or create an implementation plan.

## Quick version

- Restate the idea in its strongest form, and confirm it still means what was intended.
- List three to five assumptions it depends on, ranked by how much damage each would cause if wrong.
- Check each assumption against the rawest evidence available (paste in the actual data, records, or notes, not a summary of them) and mark it holds, breaks, or can't tell.
- Ask two to four hard questions, one at a time, only about what the evidence left open, and push back on vague answers.
- Imagine the idea failed and name the three most likely reasons, each with an early warning sign. Name who would disagree.
- State what would change the decision-maker's mind and what outside signal will show whether the call was right. If nothing would, the test has failed.
- Give a GREEN, AMBER, or RED verdict and one concrete next action with a verb and an owner.

## Where this fits

Use this sequence:

1. Generate or identify meaningful alternatives.
2. Pressure-test the leading option.
3. Make and document a decision with rigor proportionate to its consequences.
4. Plan or build the chosen approach.

**Readiness gates**

- If meaningful alternatives have not been considered, pause and generate them first. Testing one idea too early often becomes defending it.
- If the idea was pressure-tested recently and no material evidence, assumptions, or conditions have changed, do not repeat the exercise. Use the existing findings in the decision.
- Every verdict must name the next step. Do not end without a handoff.

If the test draws on internal messages, records, research, or feedback about other people, have a legitimate purpose and clear authorization to use them. Review only the minimum relevant material, leave unrelated or sensitive personal details out of the output, and keep the results within the intended access boundary.

## Rules of engagement

- Be direct. Confidence is not evidence. The goal is to be the colleague who says the idea is weak, not the one who nods.
- Attack the strongest reasonable version of the idea, not a caricature.
- Do the research before asking. Anything a source can answer, look up or request in Step 3. Ask the decision-maker only for what only they hold: their judgment, their priorities, and what they would give up.
- Cite evidence. Point to the source behind every finding. If a prior record contradicts the claim, surface it. Separate facts, inferences, and forecasts.
- Ask one forcing question at a time. Wait for an answer, assess it, and challenge vague, unsupported, or evasive answers before continuing. Do not present the full question set as a questionnaire, because that invites cherry-picking.
- Identify dissenters by relevant role, such as a finance owner, delivery lead, customer representative, domain expert, or skeptical peer. If the decision-maker knows the actual people, ask them to name who would push back. Do not invent their views.
- Keep it terse. Skip a section only when genuinely irrelevant, and state why: "Skipping: not applicable because [reason]."
- Write dates in one consistent, unambiguous format.

## 1. Steelman the claim

Restate the idea in its strongest form. Remove unnecessary hedging while preserving the actual intent. Include the action, expected result, mechanism, timeframe, and conditions required for success.

> We should [take action] because [mechanism] will produce [outcome] for [group] within [timeframe], provided that [key condition] holds.

If the original framing is already the strongest version, say so and continue. If the stronger restatement changes the intended claim, obtain confirmation before testing it.

## 2. Identify load-bearing assumptions

List three to five assumptions that must hold. Rank them by the damage caused if wrong, with the most consequential first. These are the targets for the evidence test and the forcing questions. Make assumptions observable where possible.

| Assumption | Type: fact, estimate, or belief | Current support | Damage if wrong | Smallest useful test |
|---|---|---|---|---|
| [State the assumption] | [Choose one] | [Summarize evidence] | [Low, medium, or high] | [Test or disproof method] |

Replace broad statements such as "customers will value this" with a defined behavior, segment, threshold, or willingness-to-pay condition.

## 3. Test the assumptions against raw evidence

Before asking the decision-maker anything, try to break each load-bearing assumption.

- **Find the rawest source.** For each assumption, name the source closest to reality that could confirm or break it: the underlying records, usage or event data, a transcript, the original message thread, signed commitments. Summaries, notes, and someone's account of the data are weaker. Use them only to locate the raw source.
- **Reproduce the claim.** Turn "we believe X" into "does the data show X?" and check.
- **Look for the counter-case.** Find a time this organization or someone else tried something similar, and what happened.
- **Report a status.** Mark each assumption **holds**, **breaks**, or **can't tell**, in one or two lines with the source cited. For "can't tell", name the source that would settle it and why it could not be used.

Right-size the effort: a few targeted checks per assumption, not a full sweep. Show the results before moving to the questions.

In a plain chat assistant with no connected tools, ask the decision-maker to paste the raw material itself (an export, the actual numbers, the original thread) rather than their recollection of it. If it is unavailable, mark the assumption "can't tell" and record what would settle it.

| Assumption | Status | Source | Note |
|---|---|---|---|
| [Assumption] | [Holds, breaks, or can't tell] | [Where the evidence came from] | [One-line finding, or what would settle it] |

## 4. Run forcing questions sequentially

Ask two to four questions total, one at a time. Ask only what the evidence test left open and only the decision-maker can answer. Never ask them for a fact a source holds. If the evidence already settled a category, skip it and say so. Adapt later questions to earlier answers.

Possible question categories:

- **Evidence:** The evidence test found [finding] against this. What do you know that the data does not show?
- **Falsifiability:** What would need to happen in the next 30 or 90 days to show this is wrong?
- **Counterfactual:** What similar attempt failed, here or elsewhere, and why is this case materially different?
- **Opportunity cost:** What valuable work will not happen if resources go here?
- **Second-order effects:** If this succeeds, what does the situation look like in 12 months? What could success itself break or constrain?
- **Stakeholder dissent:** Which role would object most strongly? What would that role say, and has the objection been heard directly?
- **Reversibility:** If this is wrong, what does unwinding require in time, money, commitments, trust, or disruption? Weeks, quarters, or years?
- **Null option:** What happens if no action is taken for the next three months?

The time windows and question count are adjustable defaults; pick ones that fit the decision's pace. Push for specificity. "I think it will work" is not evidence; ask for observed behavior, a comparison, or a credible commitment.

## 5. Run a pre-mortem

Assume the initiative failed after a realistic period, often 6 to 12 months. Identify the three most likely failure modes, ordered by likelihood, most likely first. Cover a wrong premise, execution risks, and external conditions where relevant.

| Failure mode | Why it could happen | Earliest warning sign | Monitoring action or owner |
|---|---|---|---|
| [Describe the failure] | [Name the mechanism] | [Observable early signal] | [Check or accountable role] |

A warning sign must appear early enough to permit a course correction, and it should be something the decision-maker can watch for now.

## 6. Surface credible dissent

First look for objections already on record: in meeting notes, discussion threads, prior decision documents, or feedback. Cite them. Then identify two or three relevant roles that could reasonably disagree and state each role's strongest likely objection. Mark an objection as a guess when no source shows it. If that perspective has not been heard directly, mark it as an evidence gap. Silence is not agreement.

Dissent is not an automatic veto. Its purpose is to reveal constraints, incentives, dependencies, and risks that supporters may miss.

## 7. Define what would change the decision

Require the decision-maker to state, in one sentence, the evidence that would reverse or materially alter the position:

> I would change my mind if [specific observable evidence] occurs by [date or decision point].

If this cannot be stated, the position is not falsifiable. Mark the pressure-test incomplete or failed rather than approving the idea.

Then name the outside judge: something other than the decision-maker or the assistant that will show whether the call was right. Good judges include a number by a date, another person's or organization's decision, or a test that runs on its own. If nothing outside can judge it, say so in the verdict.

## 8. Give a verdict and handoff

Choose one verdict and explicitly state the next step:

- **GREEN: proceed to decision.** The steelman survives, core assumptions held against the evidence, relevant dissent has been addressed, reversal costs are understood, warning signs have an owner or review mechanism, and an outside judge is named. Create a decision record and commit. For hard-to-reverse or organization-defining decisions, schedule a review point.
- **AMBER: test first.** The idea may be sound, but one or two high-impact assumptions or objections remain under-investigated. Name the gap and the cheapest credible test, such as one conversation, one document review, a small interview set, a prototype, or a short data-collection period. Run the test, then decide with the gap and its result recorded in the rationale. Do not skip to the decision while the gap is open.
- **RED: stop, redesign, or reopen options.** A core assumption broke in the evidence test or is weak, downside is unacceptable, or no meaningful falsification criterion can be named. Generate alternatives, redesign the idea, or explicitly defer it with a trigger ("re-examine when [event] happens"). Do not treat RED as approval with caveats, and do not move to a decision on a RED verdict.

End with exactly one concrete next action on one line: a verb, an owner, and a deadline when useful. "Think about it" does not count.

> Example: `Research owner: interview five target users this week and compare findings against the adoption assumption.`

**Short worked example (fictional).** Maplestone Tutoring, an invented nonprofit, is leaning toward launching a paid premium tier.

- Steelman: "A paid tier with live sessions will fund two new free cohorts within a year, provided at least 5% of current learners convert."
- Top assumption: learners will pay for live sessions. Type: belief. Damage if wrong: high.
- Evidence test: the raw survey export shows 3 of 140 responses mention live sessions, none mention price. Enrollment records show a paid weekend workshop last spring filled 11 of 40 seats. Status: can't tell, leaning against. Settled by a deposit test.
- Forcing question: "The workshop filled under a third of its seats. What do you know that the records don't show?" Answer: "People seemed keen." Pushback: "Keen is not paying. Has anyone been asked to commit money?"
- Dissent: meeting notes show the finance lead already flagged support costs growing faster than revenue. Not yet discussed, so it is a gap.
- Mind-change criterion: "I would drop this if fewer than 20 learners pre-register with a deposit by the end of next month." Outside judge: the deposit count on the pre-registration page.
- Verdict: AMBER. Next action: "Program lead: open a deposit-based pre-registration page by Friday."

## Final audit

Before closing, verify that the output contains:

- a confirmed steelman;
- three to five ranked load-bearing assumptions;
- an evidence status (holds, breaks, can't tell) for each, with sources cited;
- two to four forcing questions explored sequentially, none asking for facts a source holds;
- a pre-mortem with early warning signs;
- dissenting roles and objections, with on-record objections cited and guesses marked;
- a clear mind-change criterion and a named outside judge, or a note that none exists;
- a GREEN, AMBER, or RED verdict with its next step; and
- one concrete next action.

Common failures include skipping alternatives, asking the decision-maker for facts that were available in a source, trusting a summary over the raw data, asking every question at once, mistaking confidence for evidence, presenting guessed objections as real ones, treating unconsulted stakeholders as aligned, repeating a recent test without new facts, and issuing a favorable verdict without falsifiable criteria, an outside judge, or monitoring.

## Optional extras

- **Connected sources.** If your assistant can search your document store, databases, analytics, chat history, or notes, have it run the Step 3 checks and the Step 6 search for prior objections itself, querying raw records first and citing each finding. Keep a short guide to which source answers which kind of question so lookups stay targeted.
- **Scheduled reviews.** For GREEN verdicts on hard-to-reverse decisions, have your calendar or task tool create a review reminder tied to the mind-change criterion's date and the outside judge.
- **Linked workflows.** If you keep separate workflows for generating options, deciding, and building, have each verdict name the exact one to run next so the handoff is automatic.
- **Improve the workflow over time.** After each run, review the transcript: note any question category that added nothing, any gap the process missed, or any step that ran too long. Before changing anything, decide where each lesson belongs: in the core steps if it should change how every run works, in a separate reference note if it is detailed background or examples, or in a running lessons log if it is a one-off observation worth watching for repetition. If you keep a written rule for sorting lessons this way, check it first. Then update your own copy based on that review rather than on general impressions.
