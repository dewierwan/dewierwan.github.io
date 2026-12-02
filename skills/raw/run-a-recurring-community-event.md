---
name: recurring-events
description: Sets up the next date of a recurring community event: date, poster, event page, invites, and listing. Use when someone says set up this week's event or post the next few.
---

# Run a recurring community event

Use this when you host a regular event, such as a monthly book swap or game night, and want an assistant to set up the next one: date, fresh poster, event page, invites, and any website listing, with as few questions as possible.

## Quick version

- Give the assistant the series name, the recurrence rule (for example "first Thursday of each month"), the last event number, which upcoming dates already have events, and whether invites went out for those.
- Ask it to work out the next open date with a real calendar, not in its head, and to flag clashes such as holidays or venue closures.
- Paste last time's description and ask it to update only what changed.
- Describe your last few posters and ask for one clearly different idea, written as a single-paragraph image prompt.
- Ask for a short checklist to follow on your event platform yourself: fields in order, what to check on the live page, and the invite count you should expect.
- Ask it to draft a short final note covering what went live, any clash, and any loose ends, with the event link last.

## Authorization: confirm once, then act

For your own series, standing authorization is a sensible default. Confirm it once, in writing: the series, the usual hosts, who gets invited, and what the assistant may publish and send. After that, each new occurrence should need no questions, and the same authorization covers finishing an event an earlier run left half done. Stop and ask only when something real changes: a new venue, a price, a bigger or different audience, a public listing, or a safety issue.

Standing authorization does not override the assistant's own safety controls. If a tool blocks a send anyway, do not look for a workaround. Finish everything else in the batch, then ask the host once to approve all the sends together.

The invite step reads past guest lists. Use them only to invite people to this series who agreed to hear about future events, read only the lists you need, leave out unrelated personal details, and keep names and counts inside the host team.

Decide these once at setup, since they vary by host: usual co-hosts, whether the host is marked as going on each new event, whether a clash means "go ahead and flag it" or "ask first," and visibility, cost, and capacity defaults.

## 1. Work out the date and number

- Compute dates from the recurrence rule with a calendar or date tool. Weekday errors are the most common mistake.
- Check existing events first and skip any date already taken. "Three new ones" means the next three open dates.
- Treat an upcoming event that exists but never had invites sent as unfinished, not done. Finish it in the same run (send its invites, add any missing co-host) and mention it in the report rather than asking about it. Typical signs: no invited count, or a guest list showing only the host.
- Take the highest existing number and add one. For several events, use sequential numbers, each with its own poster.
- Check for clashes: holidays, venue closures, the host being away. Handle them by the rule you chose at setup, and always name them in the report.

## 2. Make a fresh poster

Look at the last two or three posters first so you do not repeat them. If your usual archive is unavailable, use the images on recent event pages; seeing them side by side makes repetition obvious.

Keep the series identity steady (name in the same lettering style, the core activity, a warm and simple look) and change the big idea each time, rather than "same style, new scene." Useful levers:

- **Season, weather, light:** first frost, a rainy window, long evening light.
- **Viewpoint:** looking up past a teacup, a bird's-eye view of the table.
- **One witty focal object:** a chess knight in a party hat, paperbacks stacked like a lighthouse.
- **Local texture:** a familiar street corner, the venue's door, a landmark.

One clear idea beats a busy scene. Put guardrails in the prompt: one subject, a restrained palette, clean and correctly spelled lettering, no garbled text or extra fingers, no glossy over-rendered finish. If the result repeats last time or looks obviously generated, say so and regenerate a small number of times.

Two practical habits: write the prompt as one paragraph, because in many chat tools Enter sends the message; and check whether an image actually finished before retrying after an error. For several posters, use a separate chat per prompt and an account with enough image capacity.

## 3. Build the event page

Reuse the stable parts of the last description and update the rest. Fill fields in this order, because date pickers are often fragile:

1. Title, using the series pattern, such as "Book Swap #N".
2. Date, start, and end time. Check the shown date before touching anything else.
3. Location, picking the exact venue, not a similar name.
4. Description.
5. Image. Wait for the upload to finish and confirm it shows.
6. Co-hosts and series defaults for visibility, cost, and capacity.

Know what the save button does, since some platforms publish on "Save." Then check the live page as a guest would: title, date, time, location, description, and image. If you chose host RSVP at setup, mark the host as going and confirm the count.

## 4. Invite the approved audience

Keep a short note of platform steps known to work (description text, time picker, invite flow, where the invited count appears) and reread it before a batch. Tested notes beat rediscovering the same traps.

Invite past guests one past event at a time, including any early unnumbered events. Three checks catch most errors:

- **Pick past events by exact name**, not list position. New events join the list and shift the rest.
- **Look before pressing "Select all."** Some platforms pre-select guests, and pressing it again clears them.
- **Watch the invite count** rise by roughly each group's size. If it stays flat or drops, stop and look.

After sending, confirm the final count where the platform records it, and allow a moment for pending sends to settle. New events invited from the same past events should show matching counts; a mismatch suggests a missed group.

## 5. Update the series website or listing

If the series has a website, newsletter page, or shared calendar, check how it learns about new events. Many list only links added explicitly, so skipping this step means new events never appear and any "next event" link stops at the last one listed.

Once every event in the batch is live, add all new links in one update, starting from the latest version if others edit the site too. If the update fails, say so in the report; the events still exist, so it is a follow-up, not a reason to undo anything.

## 6. Report

Keep it short: what was created, date and venue, invite count, any unfinished event you completed, any clash, whether the listing was updated, and the live link as the last line with nothing after it, so it is easy to copy.

## Worked example (invented)

Series: "Second Saturday Board Games," monthly at a neighborhood café, hosts Priya and Tom. Setup choices: invite past guests who have not opted out, mark the host as going, flag clashes rather than ask.

- Last event was #11. A calendar check gives Saturday 12 April with no event yet, so this is #12. The café closes early that day; the assistant keeps the usual slot and flags it.
- Recent posters were a meeple on a mountain and a rainy window with cards. New idea: a bird's-eye view of a game board laid out like a city park, one tiny meeple walking a dog, hand-lettered title, nothing else in frame.
- Description carries over except the date and one new line.
- Invites across 11 past sessions rise from 0 to 46 with no drops; the guest view confirms 46.

Report: "Board Games #12 is live for Sat 12 April at the café. 46 invited, website updated. The café may close early that day, so you may want to confirm the time." Link on the final line.

Later Priya asks for "three more." #13 already exists for May but has no invites and no co-host, so the assistant adds Tom, sends its invites, creates #14 to #16 for June to August, adds all links in one website update, checks that the counts match, and notes "also finished #13."

## After each run

Keep only reusable lessons, such as a platform change or an updated template, and update your notes in the same session. Put general tool mechanics in a shared note, and platform-specific steps in the tested-steps note for this workflow.

## Optional extras

For assistants that drive a browser or other connected tools:

- **Right account per site:** the image tool and event platform may use different profiles or workspaces with different limits. Verify the active account before acting.
- **Reviewing posters without a browser:** fetch recent event pages from your own list, extract each poster at small size, and join them into one strip.
- **Stale input text:** scripted sending can leave an old prompt in a chat box. Read it first; replace it if automated, keep it and tell the host if they wrote it, and clear the box when done.
- **Files:** avoid native file dialogs the tool cannot control; use the page's file input or the tool's file-chooser support. If repeat downloads are blocked, capture the image another way, such as a full-size screenshot of it.
- **Verify after layout changes:** take a fresh screenshot before clicking after anything shifts, close pickers by clicking empty background, and retype if early typing was lost.
- **Scripted invite loop:** one past event per call to stay under time limits, normalize unusual spaces before matching labels, wait for lists to load, and read the count after each pass. Save working snippets, including how to spot an unfinished event, in your tested-steps note.
- **Website from a code repository:** keep a small script that adds event links. Pull the latest version, run it once with all new links using its full path, commit with a message naming the event numbers, publish, and confirm the events appear.
