---
name: inbox-zero
description: Works email, chat, and notification inboxes to zero, giving each item one bucket and a next step. Use when someone says triage my inbox, clear my messages, or help me prioritize email.
---

# Process an inbox to zero

Help someone empty one or more inboxes (email, team chat, document comments, messaging apps) into one trusted task list. Every item ends in exactly one bucket, and nothing that needs doing lives only in an inbox or an unsent draft. Processing means deciding what each item is and where it goes, not doing the work the items describe.

## Quick version

- Paste or export the messages you want to process, any unsent drafts, your current goals, and today's most important task (MIT). Ask the assistant to put each item in exactly one bucket: **do now** (urgent, important, short), **quick win** (a couple of minutes), **delegate**, **task**, or **no action**.
- Rank by consequence, not noise: hard deadline first, then someone blocked on you, then what serves a goal, then the relationship cost of waiting. New, unread, long, or loud does not make something urgent.
- For chats, judge everything since your last real reply, not just the last message. A "thanks!" on top of an earlier question still needs an answer. A chat you flagged to reply to is never no action unless you say so.
- Work one bucket at a time in small batches, and move on only after you have acted, not just decided.
- Anything longer than your work cap becomes a task with a name, due date, and first step. Do not start the work during the run.
- Finish with counts of what was cleared, tasked, delegated, and still open, including drafts left unsent.

## 1. Setup choices

Confirm these once, or use the defaults. All are adjustable. Store them as configuration, never with message content.

| Choice | Default (adjustable) | Notes |
|---|---|---|
| Work cap for do now | About 15 minutes | Longer work becomes a task |
| Quick win threshold | About 2 minutes | Short reply, yes or no, RSVP, forward |
| Batch sizes | Do now 1, others 3 to 5 | Big lists overwhelm; tiny batches feel slow |
| Chat lookback | About two weeks | Unread views may still show older chats |
| Sources | All the user names | Mark feeds to skip entirely (such as large community groups), feeds that count only when they mention the user, and any read only on request |
| Delegated actions | None | Named sources where the assistant may clear items after confirmation |
| Draft destination | Copy-ready text | Saved in-app drafts only where authorized |
| Automated pre-sort | None | If a scheduled sweep already sorts some sources, see Optional extras |

## 2. Ground rules

1. **The user takes external actions.** Do not send, archive, delete, label, mark read, react, or mark complete unless the user has delegated that action for a named source. No bulk actions by default. When asked to archive cleared items, archive only what is finished or handed off; keep anything waiting on an unsent reply, and ask about FYIs they may still want to read.
2. **No drafts unless asked.** Never send, edit, or delete the user's existing drafts.
3. **One write by default:** when the user says "task it" about a specific item, create that one task. Never create tasks in bulk.
4. **Respect the work cap.** The real time sink on inbox days is doing the work a message describes, not replying to it.
5. **Evidence, not assumptions.** Say what the messages show. Never state the user's beliefs or decisions for them.

This workflow reads other people's messages, so use it only for a legitimate purpose: processing the user's own inbox, in sources they have clearly authorized. Read the minimum sources and information each decision needs, leave unrelated or sensitive personal details about others out of the output, and keep output inside the user's own session and task system.

## 3. Set scope, time, and goals

1. Get the date, weekday, and time from a reliable clock in the user's time zone. Never work them out mentally.
2. Map the user's words to configured sources ("email", "team chat", "comments", "chats" or a named network, "all"). If scope is unclear, default to all configured sources except request-only ones and say so in one line rather than asking. Naming a personal account counts as the request to read it, read-only.
3. Read each source's access rules before reading it. The task list is where items go, not an inbox; if the user wants to prioritize tasks, route to a planning workflow.

Then read, in parallel, only the fields you need from the user's planning system, never private fields such as journals:

- **Longer-term goals** for the current period, with deadlines and priority.
- **Weekly goals** covering today. If several records match, use the one with content.
- **Today:** intention, plan, and MIT.
- **Open tasks:** title, status, due date, so you can spot items already tasked.

If a query returns nothing where a record should exist, check the query before reporting a level as missing. If a level really is missing, say so in one line and continue; never invent goals. Summarize the goals in a few lines for yourself and judge every item against them.

**MIT check.** If today's MIT is not inbox work and the user is inside or near its planned block, ask once, before reading any inbox: "Is this the most important thing right now, or does it just feel productive?" Trust the answer.

## 4. Read the inboxes

Read every source in parallel. For each item collect: source, sender, subject or chat, date and sender of the last message, a one-line gist, and a link.

1. **Get everything from the right view.** Prefer purpose-built inbox, notification, or reply-debt views over general search, which misses saved, unread, and last-sender state. Page past result limits. A notification inbox is at zero only when every uncleared item, read or unread, is processed.
2. **Group to the decision unit.** Group email by thread. Several notes about one thing, such as comments on one document, are one decision.
3. **Open when the preview is not enough.** Skip obvious newsletters, receipts, and automated notices unless they point to a deadline, money or security issue, or a record that now needs the user. Otherwise open the full thread, and any attachment that carries the ask, before choosing a bucket. Never task an item you have not seen.
4. **Judge chats on everything unanswered, and honor the user's own flags.** Read back to the user's last real reply; a logistics exchange or friendly closer can sit on top of an older question. A chat with an unanswered question, or one the user marked to reply to, is never no action until the user says so. Unreads alone are attention debt, not priority.
5. **Respect skipped feeds, then rank direct above broadcast.** Feeds the user chose to skip stay out of every bucket and count, even when flagged; that choice overrides the flag rule. Otherwise rank direct messages above group messages, unless a group message names the user, asks them something, or carries a deadline. Old items with no open ask are usually stale; group them for one decision.
6. **Never invent links.** Copy links from tool output or use a format verified in this setup; otherwise cite sender, subject, and date.

*Example (fictional).* A chat with Robin from the Maple Street Rowing Club ends with the user's "Sounds good!" and Robin's "Great, see you there." Two messages earlier, Robin asked whether the user could host the spring meetup, and nobody answered. The chat is a quick win, not no action.

**Unsent drafts.** For every source in scope, also list unsent drafts, including text left in a messaging composer and drafts made earlier in this run. Each is an item in its own right, whatever its age. A listing is not always an open loop: stored templates, scheduled messages not yet due, and drafts whose thread no longer exists or the user can no longer open are not loose replies, so check a thread-attached draft's thread before counting it. Leave these out of counts and mention each once as what it is. If the user cannot find a listed draft, close it and do not ask again.

**Failures.** If a source fails or is disconnected, name it, the error, and the missing data. Try the safe repairs in its access rules, continue with the others, and never quietly drop a source or swap in a weaker one. Put failures at the top of the output.

## 5. Sort and rank

Put every item in exactly one bucket:

1. **Do now:** important, urgent, finishable within the cap. Aim for three to five; extras are probably tasks.
2. **Quick wins:** under the quick win threshold. The user batches these.
3. **Delegate:** someone else should own it. Name the suggested owner with brief evidence, checked against current information because roles change. If nothing is credible, say "owner unclear".
4. **Task:** work over the cap, or work that cannot happen yet. Suggest a name, any implied due date, and why. If an open task already covers it, say so and suggest clearing the inbox copy.
5. **No action:** FYIs, resolved threads, automated notices, chats that ended with nothing unanswered. Call it "no action", not "delete"; the user clears these.

Sort drafts the same way: a finished reply is a quick win (send it); one still being written is do now or a task; a stale one is a quick win to delete. A draft the user says is deliberate is listed as kept, not open.

Rank do now, and order every other bucket, by:

1. **Hard deadline or time-bound decision:** due today or tomorrow, an expiring offer, a meeting that needs a reply first.
2. **Someone blocked on the user,** applying any response-time standard they set.
3. **Ladders to a goal:** MIT, then weekly, then longer-term. Name the goal.
4. **Relationship cost of delay.** Age supports this, and channels differ: an unanswered email or direct chat a few days old usually matters more than an old saved item.

## 6. Open the run

Do not show the full sorted list. The opening message holds only:

```markdown
## Inbox zero: <date>, <sources>

**Missing data:** <failed or stale sources, or "none">
**Counts:** <N items: X do now, Y quick wins, Z delegate, T task, A no action>
**Unsent drafts:** <count by source, or "none">
```

Then go straight into the first non-empty batch in the same message.

## 7. Work the buckets, one batch at a time

Go in bucket order and stop whenever the user wants. Each message shows one batch, or one do-now item, and asks only about what is on screen. End the turn and wait. Answering questions is a decision, not completion: move on only when the user says the batch is done, and until then help them finish it.

**Formatting.** Link every item or person you name, including in recaps and question titles, and link any other conversation the user must visit. Write the items as a real numbered Markdown list, with lettered options (**a.**, **b.**) indented under each item, so the user can reply `1b, 2a`. A proper list tends to render more reliably than hand-built bullet lines, especially when items carry links (adjust to your display). When one item needs several questions, give the context and links first, then the questions as a plain numbered list with no links, in a separate message. Never show status by color alone.

**Group by person first.** When one person accounts for several items, show their pile once, split into "needs you", "discussion", and "reading or FYI", and suggest one way to batch it, such as one task or an existing one-to-one.

1. **Do now, one per message.** Read the full thread and check the calendar around any dates it mentions. Gather only the context this decision needs. Before saying the user still owes a reply or introduction, check replies inside threads and the other channels they use; it is often already done. For hiring or assessment items, use the user's chosen guidance and authorized evidence about role-relevant capabilities, role alignment, and whether an assessment distinguishes relevant performance. Write a short paragraph: who, what they want, what happens if it waits, and the recommended action, with evidence linked. Ask one to three questions only the user can answer.
2. **Quick wins.** Each item gets a link, a line saying what the thing is, and one recommended action. If a message refers to something you cannot explain, find it first rather than relaying the ask blind. When one item spans several conversations, say what each is waiting on. Say how many remain.
3. **Delegate.** Link, suggested owner, evidence. The user confirms or changes the owner.
4. **Task.** Link, suggested name, due date. Create each one the user says to task.
5. **No action.** Counts by type, naming only items the user might be surprised to see here.

*Example (fictional).* A friend writes "Still in for Lantern Night?" A search shows it is a Friday supper club dinner planned in a group chat, and the calendar shows a clash. The quick win reads:

```markdown
1. [Lantern Night](link): Friday supper club dinner from the group chat; clashes with your evening hold.
   - **a.** confirm and move the hold
   - **b.** decline
```

**Meetings.** When an item asks for a meeting, check for meetings already booked with that person soon; one often covers the ask. When a do-now item is prep for an upcoming meeting, offer a meeting-prep workflow once the user decides.

**Catch work done mid-run.** Before each new batch, check recently sent messages, drop anything already answered, and note it in one line.

**Good questions** resolve real uncertainty: whether a goal is still live, whether the user wants to handle a sensitive thread personally, whether an unfamiliar sender matters, how much time they have. Never ask what the data already answers. The user can move any item to any bucket; their choice is final.

### Drafts, only when asked

Keep the detailed drafting rules (where each kind of draft goes per source, the user's voice, and what never to do) in a separate reference, and read it only when a draft is requested. That keeps the core workflow short.

Check the request against the thread first: if a requested point repeats or contradicts what the other person said, or misreads the ask, say so in one line and draft the version that makes sense. By default, give one draft per response as copy-ready text in the final block, with the item's link directly above it, after all tool calls. Never send. The item stays open until the reply is sent.

### Creating a task

Create one record with a clear action name, open status, due date, importance, urgency, time estimate, and project or area. Estimate only the user's own part of the work, not the time others will spend. Leave the project or area blank when none clearly fits rather than guessing; a later review or automatic tagging step can fill it. Notes:

```markdown
**What:** the ask and who is waiting.
**Source:** <link, or "<network>: <contact>, <date>">
**Context:**
- Key fact or constraint, with link.
**Next step:** the first concrete action.
```

Do not pre-draft replies in the task unless asked. If an existing task is superseded rather than completed, propose an archived or cancelled status, not done. Then tell the user the item can leave its inbox.

## 8. Close and improve

Re-run the drafts check before calling any source zero. Then give a per-source status:

| Source | Cleared | Tasked | Delegated | Still open | Drafts unsent (kept) |
|---|---|---|---|---|---|
| [source] | [n] | [n] | [n] | [n] | [n (n kept)] |

If many loops remain open, say so plainly.

**Readiness check:**

- Every in-scope source was read, or its failure is named.
- Every item is in exactly one bucket, opened far enough to judge it.
- No unanswered or user-flagged chat sits in no action without the user's say-so.
- Every remaining draft is kept on purpose, explained as not a real loop, or reported as open.
- Nothing actionable lives only in an inbox.

Then audit the run for friction: a pointless question, a misfiled item, a misbehaving source, context you had to hunt for. With permission, fix the cause in general terms, never storing message content or credentials. Before changing anything, decide where the lesson belongs:

- **The core workflow,** if it changes how every run should work.
- **A source or tool reference,** if it is about how one inbox, app, or connection behaves, or how drafts work there.
- **A separate lessons log,** if it is a single observation not yet worth a rule; promote it to the workflow once it recurs.

Keeping one-off fixes out of the core workflow stops it from bloating into a list of special cases.

## Common failure modes

- Dumping every bucket at once, or moving on before the user acted.
- Doing the work a message describes instead of tasking it.
- Judging a chat by its last message, or bucketing from a preview when the ask sits in an unopened file.
- Forgetting unsent drafts, or counting templates and other non-loops as open.
- Flagging a reply as owed when it was sent in a thread or another channel.
- Relaying an ask the user cannot place, or proposing a meeting that already exists.
- Guessing an owner instead of saying "owner unclear".
- Inflating a task estimate with other people's time, or forcing a project or area that does not fit.
- Re-triaging threads a recent automated sweep already sorted, or trusting a stale or failed sweep.
- Quietly dropping a failed source, inventing links, or taking an undelegated action.
- Writing every run's lesson into the core workflow instead of the place it belongs.

## Optional extras

**Scheduled sweeps.** If an automated routine already reads some sources on a schedule, sorts items into these buckets, and drafts the quick ones into a list or dashboard:

- For a routine clear, point the user to that list and stop, offering a fresh sweep if one can be triggered.
- Run the full workflow for a deep clean, for sources the sweep does not cover, when the user asks for it by name, or when the sweep is stale (older than a threshold the user sets, such as most of a working day) or its last run failed.
- In a full run, load the sweep's open reply and decision items first. Treat them as already sorted: present them in their buckets in section 7 with their drafts, and do not re-triage those threads. Reading the inboxes then only needs to find what the sweep missed.
- If you are the sweep itself, with nobody there to answer, follow a separate short reference that says which steps apply unattended and what changes: no questions or MIT check, no writes beyond the sweep's own list, and failures recorded where the user will see them first.

**Robust goal queries.** In a database-backed planning system, use stable field identifiers rather than display names, and the system's documented date functions rather than raw string comparisons, which can silently match nothing. Inspect the schema when a query errors.

**Tick lists.** When the user must clear several saved items themselves, mirror their app's screen in its order, then re-read the list afterwards to confirm:

| # | Opening words as previewed | Date | Decision |
|---|---|---|---|
| [position] | [first words] | [date] | [✓ Clear, or Keep, with a short reason] |

**Delegated clearing.** Some tools have no quick manual way to empty a notification inbox, so the user may delegate clearing. Clear only items the user says are handled, not worth acting on, or confirmed as no action, never items decided but not yet acted on. Clearing a notification must never resolve, edit, or delete the underlying comment or record. Retry a transient error once, verify, report in one line ("Cleared 4, all verified, 29 left"), and know how to undo a mistake. A local "processed" list for chats works the same way, and can also hold skipped feeds so they do not return next run.

**Saved drafts in apps.** Where authorized, save each draft as a reply inside its own thread, using a method the user has verified keeps it attached there, and leave it open in the user's preferred app so they can edit and send. If a draft already exists, say so rather than overwriting it. If you cannot read saved drafts back, never recreate an edited one from your version; ask the user for their current text first. For copy-ready text, also copy it to the clipboard when a tool allows, and say so.
