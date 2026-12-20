---
name: message-to-task
description: Turns a message thread into researched, partly completed work, filing a task only when tracking helps. Use when someone says make this a task, track this, or deal with this message.
---

# Turn a message into a task

Use this workflow when one or more message links, copied conversations, or inbound requests may need follow-up. The goal is not to log a vague to-do but to complete as much useful work as is safe, then leave a small, clear human finish.

## Quick version

- Paste the whole conversation into your assistant, including every later reply and any linked document, and ask it to check whether the request is still live before doing anything else.
- Ask it to name the task shape (reply owed, artifact owed, decision needed, or follow-up) and rewrite the request as an outcome with a clear finish line.
- Have it draft the actual deliverable (reply, document, decision brief, or chase message) instead of describing it. Unverified facts get `[VERIFY: ...]` and gaps only you can fill get `[FILL IN: ...]`.
- Let it ask questions only if a wrong guess would cause real rework, and only after restating the full story so the choice is answerable.
- Once the draft exists, decide together whether you need a task record at all. A ready draft you can send right away needs none; deferred, multi-step, or deadline-bound work does. If you already have an open task for the same ask, paste it in so the assistant rewrites it instead of creating a duplicate.
- Ask for context first and the deliverable last, so the draft can be copied without cleanup.

This workflow is tool-independent. Use whatever messaging, document, task, calendar, and research capabilities you have, or none. Run the full flow separately for each message reference unless several references clearly concern one shared outcome.

## 1. Open the message and read the complete conversation

For every supplied message reference:

1. Open the linked message or locate the quoted message.
2. If it is a reply in a thread, open the parent and read every reply.
3. If it is a top-level message, retrieve nearby conversation context. If it has replies, read the full thread immediately, because replies often change or resolve the task.
4. Check whether replies after the linked message change the request, answer it, reassign it, or make it obsolete.
5. Open every substantive attachment, form, shared document, or cited source that could contain the real request.

Identify:

- The requester and all relevant participants, by name or clear role. Never write a task about "the person."
- The current ask, previous commitments, deadlines, and dependencies.
- The current owner of each action.
- Whether work is already complete, withdrawn, delegated, or blocked.
- Whether several people have asked about the same topic elsewhere and could be served by one consistent answer.

If the work appears already done, do not file dead work. Tell the user what later context suggests and ask before creating a record if status remains unclear.

## 2. Classify the real work

State the task shape in working notes before researching, because the "do the work" step differs for each:

1. **Reply owed:** Someone needs an answer, feedback, a decision, or a confirmation. Deliverable: a drafted reply.
2. **Artifact owed:** The user owes a document, introduction, analysis, reference, briefing, or data extract. Deliverable: the artifact or a substantial draft.
3. **Decision needed:** The conversation ends at a choice only the user can make. Deliverable: a concise decision brief plus a conditional draft reply for the likely choice.
4. **Follow-up or delegation:** The user needs to chase someone, schedule something, hand off work, or update a system. Deliverable: a drafted follow-up or a prepared internal action.

A message may contain several requests. Keep them in one task with sub-parts when they share an owner, deadline, and context. Split them only when different owners, timelines, or completion criteria make separate tracking clearer.

Rewrite the request as an outcome. For example, replace "Message about an event question" with "Send verified attendance figures and a next-step recommendation."

## 3. Gather targeted context

Research only what the task requires. Start with sources closest to the request, then expand only when needed.

Useful source types include:

- Earlier messages and topic searches for related commitments, decisions, or parallel requests. Search the topic, not just the person.
- Prior correspondence, meeting notes, and the user's own planning notes about a relationship or situation. A documented stance often answers questions you would otherwise ask, and it is the substance the draft should be built from.
- Project pages, event records, and operational correspondence for project facts. For past events, pre-event logistics messages are often the only written record of hard numbers such as counts, schedules, and process.
- Approved policies and established precedents for people-process, finance, or policy questions. When something is being set up for the first time, check for the closest existing precedent and ask the user whether it should be the default starting point.
- Authoritative records or trusted public sources for quantitative questions.
- Every substantive linked document. Review all tabs, sections, pages, and appendices. The message often surfaces only one of a document's asks; the document is the real task list, and the message is just the knock on the door.

Because this workflow reads private communications and records about other people, use it only for a legitimate purpose with clear authorization from the user and, where relevant, the organization. Consult only the minimum relevant sources and information, leave unrelated or sensitive personal details out of notes, drafts, and records, and keep all outputs within an appropriate access boundary.

For web research, follow whatever browsing policy the user has set, and apply the same rules to any helper agents. Avoid tools that create side effects unless the user has authorized them.

Stop gathering when you can either complete the preparation or name precisely what is missing. A few well-chosen sources beat many shallow ones.

## 4. Pre-complete the work safely

Do as much as is reasonable without taking irreversible external action.

- **Reply:** draft the full message in the user's voice.
- **Artifact:** create the outline, analysis, reference text, or document draft.
- **Decision:** prepare a few viable options, the key evidence for each, and a recommendation with reasons. Give a recommendation, not a survey. Add a conditional reply for the likely choice.
- **Follow-up:** draft the chase or handoff message and prepare any authorized internal update.

If the user has a style guide or approved examples, read them in full before drafting in their voice; they override any default here. Without one, start brief, because drafts usually run longer than people want. Common trims to consider:

- Drop warm-up openers and lead-in lines that announce what follows.
- Ask one simple question when that is enough, rather than a checklist of everything you might need.
- Be explicit about any future commitment that is not certain.
- Include coaching or explanation only when that is the point of the reply.

Treat these as starting points and adjust them as you learn the user's real edits (step 9).

Never invent facts, dates, amounts, names, links, or policy positions. Use explicit markers:

- `[VERIFY: confirm current figure in the reporting record]`
- `[FILL IN: first-hand observation or personal judgment needed]`
- `[SEARCH: locate the approved public link]`

Put gaps directly where they matter in the draft rather than dropping the section. A draft with two obvious blanks still saves the framing work, but warn the user that it cannot be sent as-is.

Do not send messages, email, invitations, applications, approvals, or other external communications. Drafts are the ceiling of autonomy. For approvals, payments, policy exceptions, and other governed actions, the draft should route the person through the organization's established process rather than offering an informal yes that bypasses controls.

List what you genuinely cannot do (judgment calls, sensitive relationship reads, anything needing the user's memory) as specific remaining steps, not "review and complete."

## 5. Ask questions only when truly blocked

Before asking, check whether the user's position is already documented in earlier messages, notes, decisions, or policies. A documented stance beats a fresh question.

Ask only when a wrong assumption would waste more of the user's time than the question itself, or would create risk or an inappropriate commitment. Keep it to a handful of focused questions, asked before creating any record so the answers land in the draft. Precede them with a short context recap that restores the full situation:

- who is involved and what has happened so far;
- what is now being requested;
- the real decision, trade-off, or tension;
- evidence already found; and
- the recommended default, if any.

Options without the story are unanswerable. Allow combined and custom answers, since the user may want two options at once or something else entirely. If no material fork remains, make reasonable choices, state them in the report, and let the user correct them.

## 6. Decide whether a task record is worthwhile

Make this decision after preparing the work, not before. Only once the draft exists can you see how much human effort really remains.

Skip the record when the remaining work is one short sitting with nothing to wait on, such as reviewing and sending a ready draft. A record for that would outlive the task. Provide the context and deliverable directly instead (step 8).

Create a record when one or more of these apply:

- Work is deferred or cannot be completed now.
- A deadline, dependency, or wait needs tracking.
- Several steps remain or work will span days.
- The user explicitly asked for a record and the work is still open. A request to track something that turns out to be finished does not justify a record; say so instead.

When uncertain, prefer no record for a simple reply and a record for longer-lived work. The user decides what counts as a "short sitting"; agree on a threshold once and reuse it.

## 7. Create or update a complete task record

First check for an existing record. Search the user's task system for a distinctive keyword, such as the requester's name or organization, and also for the original message link, since an earlier run may have saved it as the source. Consider only open tasks. If an open record covers the same ask, read it in full, then update it instead of creating a duplicate:

- Rewrite its notes from scratch rather than appending, because older notes go stale (for example, a line saying no one has replied when replies have since arrived).
- Revise the deadline and priority if the conversation has changed since it was filed, such as new cutoffs or reminders.

Otherwise, create a new record in the user's chosen task system. Fill these fields where supported:

- **Title:** specific and verb-first, short enough to scan.
- **Source:** the original message or conversation link.
- **Status:** the user's equivalent of not started.
- **Deadline:** only a real cutoff, explicit or clearly implied by the conversation.
- **Planned day:** only if the user has chosen a day to work on it. Do not invent one.
- **Priority:** best judgment from impact and time pressure, using the user's own scale. Someone waiting on the user generally raises urgency.
- **Estimate:** remaining human effort only, not research already done. A pre-drafted reference to review and send is a short task, not a long one.
- **Area or project:** the closest fit from the user's current list, or blank if none fits. Category lists change over time, so check the live list rather than relying on a remembered one.
- **Notes:** a self-contained handoff:

```markdown
**What:** [One-sentence request and who is waiting.]
**Source:** [Original message or conversation link.]
**Context:**
- [A few bullets: who is involved, what led here, key facts with links.]

**Pre-completed:**
[Full draft reply, artifact, decision brief, or prepared action. State where any draft is staged.]

**Remaining for the user:**
- [Specific final action.]
```

Check how your task system renders formatted notes. Many systems flatten nested bullets, so keep notes to a single bullet level and fold sub-points into the parent line.

Summarize rather than pasting an entire private conversation. After creating or updating the record, open it using the link the task system returns and confirm the title, notes, links, deadline, and fields are correct, so the user can review it too.

## 8. Report back clearly

If a record was created or updated, report in this order, with nothing trailing after the last substantive block:

1. What the task is, and whether it is a new record or an update to an existing one.
2. What was pre-completed and where any draft is staged.
3. The chosen metadata in one line.
4. Any `[VERIFY]`, `[FILL IN]`, or other blockers.

If no record was created, separate briefing from deliverable and keep the deliverable last:

```markdown
## Context for the user (not part of the reply)
- [Ask, requester, key facts, judgment calls, staged-draft location, verification flags.]

## The reply
[Draft message verbatim.]
```

Nothing should appear after the draft reply.

**Invented example.** Tomas Reyke, a volunteer coordinator at the fictional Lanternfield Reading Trust, asks in a thread how many people attended last spring's workshop and whether the user would co-host the next one. A topic search shows a colleague asked the same attendance question in another channel. The workflow classifies this as a reply owed, finds the headcount in the pre-event logistics email, drafts one answer and points the second asker to it, and marks the co-hosting question `[FILL IN: willing to co-host? dates that work]`. Because the user must decide on co-hosting and the next workshop has a date, a record is needed. Searching for "Lanternfield" and for the thread link turns up an open task titled "Reply to Lanternfield about workshop" whose notes say no one has replied yet, so the workflow reads it in full, rewrites those notes, sets the deadline to the planning call, and raises the priority. The metadata line reads: "Updated existing task: high priority, due before the planning call, a few minutes of review remaining."

## 9. Learn from what the user actually sends

The user's final edits are the best evidence of their real voice and stance. After a draft has been used:

1. Re-read the conversation and find the message the user actually sent, or ask them to paste it.
2. Compare it with the draft: what was removed, reworded, reordered, added, or left unanswered.
3. Extract only general, reusable lessons, such as preferred length, wording, decision framing, formatting, or how certain requests should be routed through process.
4. If nothing has been sent yet, check again a limited number of times, then stop. The user may have deliberately chosen not to send it.

## 10. Improve the workflow carefully

After each run, review what helped and what caused avoidable work. Update the workflow only when authorized to maintain it, and keep changes small, general, and testable.

Decide where each lesson belongs:

- **The main workflow:** rules that apply on most runs and change how the steps are carried out.
- **A reference note:** stable facts the workflow looks up, such as the shared task-shape and tracking rules, approval routing, category lists, or tool quirks and their workarounds.
- **A lessons log:** observations that may matter but are not yet proven general enough to become rules.

Useful improvements include adding a source type that reliably answered a class of requests, recording a tool limitation and its workaround, adding a genuinely distinct task shape, cutting an instruction that wasted time, or encoding a user correction as a general rule.

Encode the lesson, not the specific example. Do not turn one unusual incident into a rigid rule. If nothing generalizable was learned, change nothing; no-op runs are normal once the workflow matures.

## 11. Final audit

Before finishing, check:

- Did I read later replies and confirm the work is still live?
- Did I identify the actual deliverable rather than merely log the message?
- Did I research enough, but not excessively, and within the user's browsing rules?
- Did I draft or prepare the useful work, including a conditional reply for any decision?
- Did I avoid sending, approving, or committing externally?
- Are unsupported facts and links clearly marked rather than guessed?
- Did I decide on a record only after preparing the work?
- If a record was needed, did I search by name and by source link, and update an open match instead of duplicating?
- Does any record have fresh notes, full context, a real deadline (or none), verified fields, formatting that renders correctly, and specific remaining steps?
- Is the deliverable the final block of my report?

## Optional extras

These help when your assistant has connected tools.

- **Parsing message links.** Many messaging tools encode the conversation ID and a message timestamp in the link, plus a separate parent identifier when the message is a thread reply. Use the parent identifier to fetch the whole thread. If an exact-timestamp lookup returns nothing, query a small window around it.
- **Recovering identities.** If sender names come back blank, recover them from mentions in the text or by looking up the user ID.
- **Building an evidence base.** For references or feedback, searching for messages a person authored can surface concrete examples of their actual work.
- **Finding duplicates.** If your task system has a command or reference note describing its operations, read it first. Run a list query on a distinctive name and on the source link, keep only open tasks, fetch the full record of any match, and use the update operation rather than deleting and recreating, so links and history are preserved.
- **Confirming the record.** Use the record link returned by the create or update operation, and open it in the background if your environment allows, rather than building the link by hand.
- **Staging drafts.** If authorized, stage the reply as an unsent draft in the right thread so finishing is one click, and keep the same text in the task notes. Check how the tool renders lists; some need a blank line before a list or the items show as plain text.
- **Scheduled review.** If the environment supports delayed reminders, schedule the step 9 check after a delay you choose, adjusted for working hours and urgency. The reminder should name each staged draft, its conversation location, and where the draft text is stored, and allow a couple of follow-up checks at growing intervals before stopping.
- **Shared method and lesson rules.** If you maintain several workflows, keep shared rules (task shapes, the tracking test, where lessons go) in one short reference note and have each workflow read it, with workflow-specific rules taking precedence.
- **Versioning.** If the workflow lives in a file under version control, commit each improvement with a short, dated message so changes are easy to review or revert.
