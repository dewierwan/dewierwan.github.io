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
| Sources | All the user names | Note feeds to skip, feeds that count only when they mention the user, and any read only on request |
| Delegated actions | None | Named sources where the assistant may clear items after confirmation |
| Draft destination | Copy-ready text | Saved in-app drafts only where authorized |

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

Then read only the fields you need from the user's planning system, never private fields such as journals: longer-term goals with deadlines, weekly goals covering today (if several match, use the one with content), and today's intention, plan, and MIT. Also read open tasks (to do and in progress) through the task system's own list function, filtering locally to names and planned days, so you can spot items already tasked. If a level is missing, check the query first, then say so in one line and continue; never invent goals. Summarize the goals in a few lines for yourself and judge every item against them.

**MIT check.** If today's MIT is not inbox work and the user is inside or near its planned block, ask once, before reading any inbox: "Is this the most important thing right now, or does it just feel productive?" Trust the answer.

## 4. Read the inboxes

Read every source in parallel. For each item collect: source, sender, subject or chat, date and sender of the last message, a one-line gist, and a link.

1. **Use the right view.** Prefer purpose-built inbox, notification, or reply-debt views over general search, which misses saved, unread, and last-sender state. Page past result limits. A notification inbox is at zero only when every uncleared item, read or unread, is processed.
2. **Group to the decision unit.** Group email by thread. Several notes about one thing, such as comments on one document, are one decision.
3. **Open when the preview is not enough.** Skip obvious newsletters, receipts, and automated notices unless they point to a deadline, money or security issue, or a record that now needs the user. Otherwise open the thread, and any attachment that carries the ask, before choosing a bucket. Never task an item you have not seen.
4. **Judge chats on everything unanswered.** Read back to the user's last real reply; a closer can sit on top of an older question. A chat with an unanswered question, or one the user marked to reply to, is never no action until the user says so.
5. **Apply filters, then rank direct above broadcast.** Feeds the user chose to skip, such as large community groups or cold messages from strangers on a chosen network, stay out of every bucket and count, even when flagged. For filtered cold messages, show only senders who clearly clear the user's bar, each with one line on why; a routine cold ask rarely does. Otherwise rank direct messages above group messages unless a group message names the user or asks them something. Old items with no open ask are usually stale; group them for one decision.
6. **Never invent links.** Copy links from tool output or use a format verified in this setup; otherwise cite sender, subject, and date.

*Example (fictional).* A chat with Robin from the Maple Street Rowing Club ends with the user's "Sounds good!" and Robin's "Great, see you there." Two messages earlier, Robin asked whether the user could host the spring meetup, and nobody answered. The chat is a quick win, not no action.

**Unsent drafts.** For every source in scope, list unsent drafts, including composer text and drafts made earlier in this run. Each is an item, whatever its age. Templates, scheduled messages not yet due, and drafts whose thread no longer exists are not open loops: mention each once and leave it out of counts. If the user cannot find a listed draft, close it and do not ask again.

**Failures.** If a source fails, name it, the error, and the missing data. Try the safe repairs in its access rules, continue with the others, and never quietly drop a source or swap in a weaker one. Put failures at the top of the output.

## 5. Sort and rank

If you keep a shared triage method used by several workflows (ranking rules, response-time targets, how fast each channel goes stale), load it here. This workflow's source rules, review order, and permissions take precedence over it, and unattended runs follow their own instructions. Without one, use the buckets and ranking below.

Put every item in exactly one bucket:

1. **Do now:** important, urgent, finishable within the cap. Aim for three to five; extras are probably tasks.
2. **Quick wins:** under the quick win threshold. The user batches these.
3. **Delegate:** someone else should own it. Name the suggested owner with brief evidence, checked against current information because roles change. If nothing is credible, say "owner unclear".
4. **Task:** work over the cap, or work that cannot happen yet. Suggest a name, any implied due date, and why. If an open task already covers it, say so and suggest clearing the inbox copy.
5. **No action:** FYIs, resolved threads, automated notices, chats that ended with nothing unanswered. Call it "no action", not "delete"; the user clears these.

Sort drafts the same way: a finished reply is a quick win; one still being written is do now or a task; a stale one is a quick win to delete. A draft the user says is deliberate is listed as kept, not open.

Rank do now, and order every other bucket, by:

1. **Hard deadline or time-bound decision:** due today or tomorrow, an expiring offer, a meeting that needs a reply first.
2. **Someone blocked on the user,** applying any response-time target they set.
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

**Formatting.** Link every item, person, or conversation you name, including in recaps. Write items as a real numbered list with lettered options indented under each, so the user can reply `1b, 2a`. When one item needs several questions, give context and links first, then the questions as a plain numbered list in a separate message. Never show status by color alone.

**Group by person first.** When one person accounts for several items, show their pile once, split into "needs you", "discussion", and "reading or FYI", and suggest one way to batch it, such as one task or an existing one-to-one.

1. **Do now, one per message.** Read the full thread and check the calendar around any dates it mentions. Gather only the context this decision needs. Before saying the user still owes a reply, check thread replies and other channels; it is often already done. For hiring or assessment items, use the user's chosen guidance and evidence about role-relevant capabilities and role alignment. Write a short paragraph: who, what they want, what happens if it waits, and the recommended action, with evidence linked. Ask one to three questions only the user can answer.
2. **Quick wins.** Each item gets a link, a line saying what the thing is, and one recommended action. If a message refers to something you cannot explain, find it first rather than relaying the ask blind. Say how many remain.
3. **Delegate.** Link, suggested owner, evidence. The user confirms or changes the owner.
4. **Task.** Link, suggested name, due date. Create each one the user says to task.
5. **No action.** Counts by type, naming only items the user might be surprised to see here.

*Example (fictional).* A friend writes "Still in for Lantern Night?" A search shows it is a Friday supper club dinner planned in a group chat, and the calendar shows a clash. The quick win reads:

```markdown
1. [Lantern Night](link): Friday supper club dinner from the group chat; clashes with your evening hold.
   - **a.** confirm and move the hold
   - **b.** decline
```

**Meetings.** When an item asks for a meeting, check for one already booked with that person soon; it often covers the ask. When a do-now item is prep for an upcoming meeting, offer a meeting-prep workflow once the user decides.

**Catch work done mid-run.** Before each new batch, check recently sent messages, drop anything already answered, and note it in one line.

**Good questions** resolve real uncertainty: whether a goal is still live, whether the user wants to handle a sensitive thread personally, whether an unfamiliar sender matters, how much time they have. Never ask what the data already answers. The user can move any item to any bucket; their choice is final.

### Drafts, only when asked

Check the request against the thread first: if a requested point repeats or contradicts what the other person said, or misreads the ask, say so in one line and draft the version that makes sense. By default, give one draft per response as copy-ready text at the end, with the item's link directly above it. Never send. The item stays open until the reply is sent. Keep detailed per-source drafting rules in a separate reference, read only when needed.

### Creating a task

Only when the user asks to task a specific item, create one record through the task system's own create function, once for that item. Follow the user's usual task-creation rules for priority and dates: a clear action name, open status, due date, importance, urgency, time estimate, and project or area. Estimate only the user's own part of the work. Leave the project or area blank when none clearly fits rather than guessing; an automatic tagger, if the user has one, can fill it later. Notes:

```markdown
**What:** the ask and who is waiting.
**Source:** <link, or "<network>: <contact>, <date>">
**Context:**
- Key fact or constraint, with link.
**Next step:** the first concrete action.
```

Do not pre-draft replies in the task unless asked. If an existing task is superseded rather than completed, propose an archived or cancelled status, not done. Then tell the user the item can leave its inbox, and give the record link the task system returned rather than building one by hand.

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

Then audit the run for friction: a pointless question, a misfiled item, a misbehaving source, context you had to hunt for. With permission, fix the cause in general terms, never storing message content or credentials. Put a lesson in the core workflow only if it changes every run; put source-specific behavior in that source's reference and shared ranking or timing rules in the shared triage method; log one-off observations separately and promote them once they recur. This keeps the workflow from bloating into a list of special cases.

## Common failure modes

- Dumping every bucket at once, or moving on before the user acted.
- Doing the work a message describes instead of tasking it.
- Judging a chat by its last message, or bucketing from a preview when the ask sits in an unopened file.
- Forgetting unsent drafts, or counting templates and other non-loops as open.
- Flagging a reply as owed when it was sent in a thread or another channel.
- Surfacing filtered feeds or cold messages the user chose to skip.
- Guessing an owner instead of saying "owner unclear".
- Quietly dropping a failed source, inventing links, or taking an undelegated action.

## Optional extras

**Scheduled sweeps.** If an automated routine already sorts some sources into these buckets on a schedule:

- For a routine clear, point the user to its list and stop. Run the full workflow for a deep clean, for sources the sweep skips, on request, or when the sweep is stale (past a threshold the user sets) or failed.
- In a full run, load the sweep's open items first, requesting only the fields you need and leaving out large ones such as prepared drafts, which can overflow what you can read at once. Fetch a prepared draft only for items you are about to show, and check it against today's date and the thread's newest messages; items more than about a day old are often out of date. Do not re-triage those threads; reading the inboxes then only finds what the sweep missed.
- If you are the sweep itself, follow a short unattended reference: no questions or MIT check, no writes beyond the sweep's own list, and failures recorded where the user will see them first.

**Robust goal queries.** In a database-backed planning system, use stable field identifiers rather than display names, and documented date functions rather than raw string comparisons, which can silently match nothing. Where the task system offers its own list and create commands, prefer them over raw database calls.

**Tick lists.** When the user must clear several saved items themselves, mirror their app's screen order, then re-read the list afterwards to confirm:

| # | Opening words as previewed | Date | Decision |
|---|---|---|---|
| [position] | [first words] | [date] | [✓ Clear, or Keep, with a short reason] |

**Delegated clearing.** Where the user delegates clearing a notification inbox, clear only items they say are handled or confirmed as no action, never items decided but not yet acted on, and never touch the underlying comment or record. Retry a transient error once, verify, and report in one line ("Cleared 4, all verified, 29 left"). A local "processed" list for chats works the same way and can hold filtered items so they do not return.

**Saved drafts in apps.** Where authorized, save each draft inside its own thread with a method verified to keep it there. If a draft already exists, say so rather than overwriting it, and never recreate an edited draft from your version; ask for the current text.
