---
name: access-check
description: Finds content about an incoming person in shared chat, docs and database tools and recommends what to restrict first. Use when adding a new hire or advisor, or checking before you add someone.
---

# Check before granting access

Use this workflow before adding a new hire, advisor, contractor or collaborator to a shared chat workspace, a knowledge base, a records database, or any mix of these. It answers one question: **once they join, could they read anything about themselves that should not be visible to them?** It then recommends what to restrict, move or redact before you grant access.

## Quick version

- List every way the person might be recorded: full name, surname alone, first name, nicknames, likely misspellings, their chat handle, and every email address they have used with you.
- Write down exactly what they will be able to see: which channels, spaces, shared databases and record tables. Everything else is out of scope.
- Search each visible space yourself for every name variant and email. Paste the relevant hits (with their location and link) into your assistant. Include whole threads, record comments and note fields, not just the first message.
- Ask the assistant to rate each hit: **▲ Hide** (fix before they join), **◆ Consider** (your call), **○ Fine** (checked, harmless). Flag anything they would find hurtful, misleading or awkward, or that reveals plans about them they do not know about.
- Ask for a short report that leads with the count of ▲ and ◆ items and whether anything blocks access today, with one linked item per finding.
- Change nothing until you have decided. After fixing, search again to confirm nothing visible remains.

## 1. Set the scope and gather inputs

Look only for content that mentions the incoming person directly. Ignore other sensitive material, however interesting, unless it is about them.

Run this only if you are authorized to manage access to these systems, such as a workspace admin or the person's sponsor, and search only the systems the person is about to join. Quote only the line needed to judge a finding; for health, family or other personal-life details, name the category (for example "mentions a family matter") instead of repeating it. Send the report only to the requester, never to a shared space.

| Input | Why it matters |
|---|---|
| Full name, nicknames, likely misspellings | Catches mentions that exact-name search misses |
| Every email they have used with you (personal, school, work) | Record databases often file people by email, and many people have several |
| Chat user ID or handle, if they already have one | Catches tagged mentions |
| A disambiguator, such as a profile link or past employers | Rules out people with the same name |
| Which private channels, restricted spaces and databases they will get | Defines what they can actually see |

Agree in advance what "standard access" means in your organization. A reasonable default: every public channel and every open knowledge-base space, with no private channels or restricted spaces. For databases, decide whether staff get the whole workspace and contractors get only the databases for their project; adjust to your own policy.

## 2. Identify the person

1. Look up the person in the user directory of each system.
2. Many first names are shared. Keep the disambiguator handy and drop namesakes as you go.
3. List the spelling variants you will search (for example a surname with swapped vowels or a missing letter).
4. Collect every email address you find along the way. Each new one becomes a search term.

## 3. Map what they will and will not see

This decides what counts as exposed. Skip what they cannot see, but say what you skipped.

- **Usually not visible:** direct messages and group messages they are not in; private channels they will not join; closed or restricted spaces they will not join, such as a hiring space holding reference notes, unless they are joining that team; the requester's personal or private spaces and databases (if the requester excludes them); pages in another user's private section.
- **Usually visible:** public channels; private channels they will join; every page in shared spaces and shared databases, including meeting notes, strategy, projects and archives. Hiring pages left in an open space count as visible even when a separate closed hiring space exists.
- **Records databases:** every database they are given, including synced or linked copies. A value entered in one database (such as a rating on an application) may also appear in others, so withholding one database does not hide it.

Rules for unclear cases:

- **Keep a list of the requester's private locations.** Ask which databases or folders are private to them, and recognize search hits by the location path shown. Private locations get renamed, so record former names too, and treat a hit under any of them as not visible.
- **Search tools often cannot see page-level permissions.** A page may be restricted while still sitting in a shared database, and search returns it anyway. Treat every page in a shared space as visible unless the requester confirms it is restricted. Then move it to the skipped list as "restricted, confirmed by requester".
- **Pages with no parent location** (for example auto-generated meeting notes) are often private to their creator. Treat them as not visible unless they show explicit sharing or the requester says otherwise.
- **System-generated user profile pages** usually carry no content. Skip them. An access error on them is expected and not worth reporting.

## 4. Search the chat workspace

Cover every channel you are allowed to search:

- Full name, surname alone, and each misspelling, newest first. Page through results until they stop being about the person.
- First name alone, to catch casual mentions. Skim for context and drop namesakes.
- Their user ID as a keyword, to catch tagged mentions.
- Any announcement about adding them. Read the full thread, since colleagues may have replied with concerns.

For each relevant hit, record the channel type and a permanent link. Read the full thread around any hit that has replies. Direct messages are not visible to the person, but list them with links in the skipped section so the requester knows they were seen.

## 5. Search the knowledge base

1. Search the full name, each misspelling, and the name combined with their main employers or role. Ask for a large page of results.
2. If the requester's private space is excluded, run the same searches (including the employer and role combinations) limited to that space. Exclude every hit the limited search returns, even when the unfiltered search also shows it. Judge by this limited search, not by the location path: pages under generic-looking paths such as an archive or task list can still sit inside the private space.
3. Open every remaining hit that mentions the person beyond a passing name-drop. Read the full text and check its location against your visibility map.
4. Check structured properties as well as body text: hiring status fields, pipeline stages, contact-relationship fields, and similar.
5. If a page fails to open, report it with its link and ask the requester to check it by hand.

## 6. Search records databases

Run this when the person will get database access and has any history with your organization recorded there: for example they applied to, took part in or helped run a program, applied for funding, or were paid by you.

1. **Resolve identity first.** In your contacts or people table, find every row matching their full name (try lowercase too) or any known email. Add each new email you find to your search terms. Rule out namesakes with a profile link or similar.
2. **Do not trust an empty keyword search.** Many database tools skip computed, formula or lookup fields in keyword search. Filter directly on the specific name, email and link fields instead, and request the fields you need.
3. **Sweep in order of likely yield.** Start with applications, program participation, funding requests and contact records, then events, community and payments. Skip tables unlikely to hold opinions about people, such as website content or outreach logs.
4. **Look for what others wrote about them:** ratings and who gave them, AI-generated summaries or screens, reviewer and decision notes, private peer feedback, project grades, referrals, flags and conduct reports.
5. **Search other people's records for their name.** Read the applications of close collaborators or co-founders, which often describe them.
6. **Read comments on every matched record.** Comments often hold the bluntest remarks.
7. **List what you could not reach.** If your tool covers only some databases, name the others that could hold them and ask the requester to check those by hand.

## 7. Judge each mention

Flag a mention when the person would plausibly feel hurt, misled or awkward reading it, or when it reveals plans about them that they do not know about.

**Flag:**

- Candid assessments: doubts about their skills, commitment or results.
- Hiring, offer, compensation or persuasion strategy aimed at them, including records marking them as a lost or declined candidate.
- Other people's plans for them that they may not know about.
- Reference feedback, gossip, or health, family or personal-life details.
- Colleagues' doubts about what they contribute.
- In records: a lukewarm or negative rating with the reviewer's name beside it, a blunt AI summary or screen, a private peer rating or project note, a reviewer's opinion on a declined request.

**Do not flag:**

- Neutral mentions: event replies, being tagged on a link, a field recording who introduced them.
- Praise and accurate bios.
- A bare accept, reject or top rating that tells them nothing they do not already know.
- Their own advice recorded in meeting notes. **Exception:** if those notes include their candid remarks about third parties, mention this once. They may not expect those remarks to sit in a team-wide space.

Rate every finding with a word and a symbol, never color alone:

| Rating | Meaning |
|---|---|
| **▲ Hide** | Restrict, move or redact before they join |
| **◆ Consider** | Mild; the requester decides |
| **○ Fine** | Checked and harmless; listed briefly for completeness |

## 8. Report

Lead with the answer: the number of ▲ and ◆ items, and whether anything blocks granting access today. Then list one item per finding:

- Bold rating, then the page, message or record label as a short hyperlink (for example `[#announcements, 4 Oct](link)`), never a bare URL
- Where it lives, and whether the person would see it
- The exact line that matters (or the category, for sensitive personal details)
- Recommended fix: restrict the page, move it to a private space, or redact one line
- For database records, which usually cannot be restricted one at a time: name the fields to clear on the source record and list every copy of the value. Synced copies follow the source; frozen or exported copies need their own edit. Note that a cleared value may stay in the record's revision history, which other collaborators can often open, so only deleting the record removes it fully.

Every item gets its own working link, including **○ Fine** items, skipped direct messages and individual records. The requester will check each one, so an item without a link is not useful. Close with failed fetches, the list of what was skipped as not visible, and any databases you could not reach.

If the person is currently taking part in or helping run a live program, say when it ends. Feedback about them often arrives then, so the database sweep needs a re-run.

**Invented example.** Before adding Jordan Vale, a fictional advisor from the fictional Maple Street Studio:

> **1 ▲, 2 ◆. One item blocks access today.**
>
> - **▲ Hide** [Hiring pipeline: Jordan Vale](link). Open projects space, visible. Status field "Declined, revisit later"; note: "unsure about follow-through." Fix: restrict the page or move it to the closed hiring space.
> - **◆ Consider** [Advisory board planning](link). Strategy space, visible. "Jordan might push for equity; hold firm." Fix: redact the line.
> - **◆ Consider** [Program applications: Jordan Vale](link). Applications database, visible; also synced to the participants database. Rating "Neutral" with reviewer name. Fix: clear the rating and reviewer fields on the source record; the synced copy follows. The old value stays in revision history.
> - **○ Fine** [#announcements, 4 Oct](link). Welcome post, all positive replies.
>
> Skipped as not visible: 2 direct messages ([1](link), [2](link)); 1 page in a private meeting database ([link](link)); 1 reference-call note in the closed hiring space ([link](link)). Not reachable: the archived events database; please check by hand.

## 9. Make changes

Do not change permissions, move pages, clear database fields or edit content without explicit approval. Moving or redacting someone else's page is a material change, so confirm with its owner where appropriate. Prefer restricting access over deleting, and do not delete or alter records under a retention duty, a legal hold, or the person's legal right to access data about them; if unsure, flag it for the right owner. After approval, make the edits, then re-run the searches to confirm nothing visible remains.

## Common failure modes

- Searching only the exact name and missing misspellings, nicknames, tagged IDs or other email addresses.
- Confusing a namesake with the person.
- Assuming a page is private because search cannot show its permissions.
- Treating a closed space as visible when the person is not joining that team, or missing sensitive pages left in an open space.
- Missing a private location because it was renamed, or reporting it as exposed.
- Deciding whether a hit is in the private space from its path instead of from the limited search.
- Reading only the first message and missing a critical reply in the thread.
- Missing sensitive content stored in page properties, record fields or record comments rather than body text.
- Trusting an empty database keyword search that skipped computed fields.
- Hiding one database while the same value still shows through a synced copy.
- Assuming a cleared field is gone when revision history still shows it.
- Acting on findings before approval.

## Optional extras

- **Parallel searches.** With an agent connected to your chat, knowledge and database tools, run all name and email variants at once and ask for detailed results so each hit comes back with a permanent link.
- **Scoped exclusion search.** If your knowledge tool can limit search to one space, run every name and employer query limited to the requester's private space and exclude everything it returns, instead of guessing from titles or paths.
- **Database reference note.** Keep a short note of your record tables, the fields that hold names, emails, ratings and reviewer notes, ready-made filter queries, which databases sync into which, and which ones your tools cannot reach. Read it before each database sweep.
- **Reusable location list.** Keep a short note of private locations (current and former names), closed team spaces, shared databases and typical access bundles, so each check starts from an accurate visibility map.
- **Re-check routine.** After fixes, or when a live program ends, have the agent re-run the same saved queries and report only items still marked ▲ or ◆.
