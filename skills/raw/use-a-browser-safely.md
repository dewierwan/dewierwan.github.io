---
name: use-a-browser-safely
description: Completes browser tasks safely: least invasive route, verified account and fields, approval before irreversible steps. Use when filling forms, fixing dashboards, or working in a signed-in app.
---

# Use a browser safely

Use this workflow when a task has to happen in a web browser: filling a rendered form, changing a dashboard setting, collecting information from a page that only renders with scripts, or working in a signed-in session the user has authorized. It keeps the work on the least invasive route and proves each change landed before anything irreversible happens.

## Quick version

These steps work even with a plain chat assistant that guides you while you do the clicking.

- **Look for a shortcut first.** Ask whether the service has an export, official integration, API, or simple form you can use instead of clicking through a complex page. If you already know which tool you want to use, say so and use it.
- **Check where you are.** Before changing anything, confirm the signed-in account, the workspace or environment, and the exact item you will change. A "permission denied" page usually means the wrong account.
- **List the fields before typing.** Note each field's label, whether it is required, and its kind (one line, multi-line, rich text, dropdown, checkbox, date, upload). Do uploads and dropdown, checkbox, and date choices first, because they can reset text you already typed.
- **Read back every field.** After typing, click somewhere neutral and check the value is still there and complete. If the form saves automatically, reopen it and check the saved values.
- **Stop before the final button.** Confirm required fields, values, cost, and whether the action can be undone. For payments, sends, bookings, publishing, deletions, access changes, moves to another workspace, or "cannot be edited" forms, make sure you have a clear yes for that exact action. Ask again only if something material differs, such as a new charge or an unexpected recipient.
- **Look for proof afterward.** A confirmation message, reference number, or saved record. If you see an error, or an item is not where you expect, check whether the action already happened before retrying.

## 1. Follow the central rule

> Inspect the page before you edit anything. Read back every field you change. Do not click the final button until verification passes and the account, target, and authorization are clear.

A fill command usually reports success as long as it did not throw an error. It does not check that the app's internal state updated, that moving focus away committed the value, or that the field kept the content. **The caller verifies. Always.**

## 2. Choose the least invasive route

If the user names a specific tool or route, follow it. Otherwise use the first route that fits.

1. **Supported interface.** An appropriate API, official integration, connector, or export. For a public form, check the service's documentation or your available integrations for a supported way to submit it. Naming a form does not by itself mean the user wants it clicked through; the route is still your choice. Some search and booking widgets sit on a plain public request that is easier to call than the widget is to drive. If the interface cannot do the job as intended, move to the browser.
2. **Isolated headless browser.** The default for anything that does not need the user's identity: public forms, extraction, UI testing, screenshots. It never touches the user's own browser. If plain requests come back empty or as a placeholder, the content needs scripts to render, so use this route.
3. **The user's signed-in browser, in background tabs.** When the task needs the user's live session. Anything that works headless stays headless.

**Check each capability once.** If an integration handles most of a task but lacks one action, do only that step through the browser, with the same checks as any other change. For example, if an integration can read a draft but only the page can publish it, check the draft through the integration, publish in the browser, and reread the live version. Do not repeat searches for a capability you already know is missing.

**Limits.** Do not use undocumented endpoints to get around access controls, terms, rate limits, or anti-abuse systems. In a signed-in session, do not change anything by calling internal endpoints from page scripts; such requests can end the session. Reading state the page already holds is lower risk.

**When a person has to act.** If a site blocks automation during general research, accept it and move on; escalate to the signed-in browser only when the user explicitly asked for a task on that site. Human-verification checks, security keys, multi-factor prompts, account choosers, sign-in, consent screens, paid plan choices, and card entry belong to the user. Leave the tab open, say exactly what to do, then re-verify and continue. If you can foresee several such steps, ask once for all of them. Never simulate, bypass, or weaken these checks. If a page refuses automation entirely, prepare everything the user needs (files, exact text for each field), hand over numbered steps, and verify afterward where you can.

## 3. Pick the automation style and workspace

- **Step-by-step tool calls** suit one click, one snapshot, or short tasks.
- **A standalone script** suits long text, many fields, heavy single-page apps, or repeatable runs. If an interactive tool crashes or reports that the page closed, switch to a script rather than rescuing the session.

Give each task its own uniquely named working folder for scripts, field records, and screenshots. A shared folder lets parallel sessions overwrite each other, so you might verify the wrong run. Pass secrets through environment variables or a secrets store; never hard-code or log them.

## 4. Protect identity, privacy, and the user's browser

When the task reads private messages, records, or information about other people, confirm a legitimate purpose and clear authorization. Use only the minimum relevant pages and data, keep unrelated or sensitive personal details out of screenshots, logs, and reports, and share results only within the requester's appropriate access boundary.

**Rules for the signed-in browser:**

- **Announce, then work in the background.** For example, "Updating the billing contact in a background tab." If the user already authorized it for this task, do not ask again. General phrases like "use my browser" or "I'm signed in" authorize the session, not taking over the screen. Never fall back to desktop-level keystrokes, operating-system scripting, native app control, or bringing a window forward. Leave the user's active tab and clipboard alone, and show a page only when the user asks to see it.
- **Use only your own tabs.** Open fresh background tabs and do the work there. Open apps at their main address; alternate or outdated addresses can redirect and drop the task tab. If a step would activate a window or steal focus, stop that step and find another route or ask. Do not touch the user's tabs unless they point to one, and close only tabs you opened.
- **Pick the profile directly.** Classify the task (personal, work, test, production); if the user says which, that settles it. Never choose a profile by tab contents, list order, display name, or a generic "current browser" option, which often picks the last-used profile. Rely on a stable identifier and verify the account. If your tools provide a separate launcher or connection for each profile, use the one that matches the classification; such a setup may exist only on some devices, so check what this device offers.
- **Opening a window is not the same as connecting to it.** If the needed profile is not available and the task is authorized, you may launch it yourself without asking, behind the user's work so it does not take focus. Give it a short, adjustable wait to become available, list connections again, and confirm your tools are acting in that profile before doing anything.
- **Connection errors.** Retry once in the background. If an error points to sign-in or an unsupported authentication method, check the tool's login status; any change to billing or plan is the user's decision. After a login change, an old session may need to be replaced.
- **Never quit or restart the browser to recover a connection.** It closes everything the user has open.

**Account preflight gate.** Before any write, answer: Which account (read from a reliable account page)? Which environment? What exact item will change? If any answer is unclear, stop and ask. When several accounts are signed in at once, the address may carry an account selector; check that it points to the intended account. An error right after navigating may only mean the page is still loading; wait and retry once. Re-run the gate after switching browsers or profiles.

**Admin versus everyday views.** Admin consoles often need a separate admin account behind a passkey or security key, so ask the user to sign in and complete that step. Settings for one object can be split between the admin console and the everyday app. Work out where each needed setting lives before you start.

## 5. Set the task boundary and authorization

Before navigating deeply, identify the target, what will change, the minimum information needed, fields that need the user's judgment, and whether the final action can be undone.

- **Finish routine work.** Reversible changes within the request, including the user's own preferences, proceed after normal verification.
- **Check consequential actions against the approval.** Payments and recurring charges, bookings, sends, invitations, publishing, deletions, ownership or membership changes, moving items to another workspace or organization, syncing data elsewhere, and anything labeled "cannot be undone" need approval for that target and impact. Find these before you start, including buttons that go live with no confirmation dialog. If the user already approved the exact action, an expected confirmation dialog is part of it: inspect the dialog, proceed, and verify. Keep any fresh confirmation or handoff the site or user requires. If approval is missing, record the pre-action state and ask.
- **Carry approval through recovery.** The original approval and any exclusions still apply after a tool change, a retry, or a switch to another route. Ask only for a missing decision or a materially different consequence, such as a second edit the user has not reviewed, an unexpected recipient, or a charge. Finish independent work while you wait.
- **Autosaving forms have no separate submit.** Each edit can count as final. Settle values and approval first, and leave a field empty until you are sure of it.
- **Ask for missing details in one round.** Learn what the whole flow needs, then ask once. Enter only what each step requires.
- **Reading can leave a visible footprint.** Some sites show others that the user viewed them or opened a message. Get the user's yes for such a task once, up front.
- **Credentials stay with the user.** Set up everything around a key or password, then give exact steps to enter it. Never move secrets by automated copy and paste, and do not screenshot or fully extract pages that display keys; redact anything captured.

Honor an explicit request to review first. If authorization is missing, prepare and verify the full result, show it, and ask only for the final action.

## 6. Inspect the page before editing

List every relevant control with its kind, label, required state, current length, and whether it is the real editor, a wrapper, or a hidden sync field.

```text
// Pseudocode: adapt to your automation library
for each c in page.findAll('input, textarea, [contenteditable], [role=textbox]'):
  record { tag, type, label: accessibleLabel(c), required, length }
save to WORK_FOLDER + '/form-before.json'
```

Watch for:

- **Look-alike controls.** Single-line inputs strip line breaks silently. Rich-text editors keep an internal model and may ignore direct value changes. A hidden input beside a visible editor looks fillable, but the form reads the visible editor; follow the label relationship to the real element.
- **Unstable order.** Never address fields by position; use labels or visible text.
- **Incomplete page text.** Extraction can skip panels or be cut off on long pages. Check a screenshot, and extract only the section you need.
- **Wider effects.** Setup wizards may switch on defaults, and bulk tools may reset broader settings. Review each default and warning, and take the narrowest path.

## 7. Use the right interaction for each control

| Control | Preferred interaction | Watch for |
|---|---|---|
| Single-line input | Normal fill | Line breaks removed; length limits. |
| Multi-line text area | Fill, then move focus away; if ignored, type | Some apps commit only on blur or real input. |
| Rich-text or code editor | Click, select all, delete, insert with keyboard-style input, blur | Direct writes may be ignored. |
| Dropdown or combobox | Choose by exact visible option text, wait to settle | Selection can re-render the form. |
| Checkbox or radio | Read state first; click only if it must change | Clicking toggles a correct value. |
| Date or time picker | Set values, close by clicking neutral background, check the summary | Close or clear buttons may wipe values. |
| File upload | Confirm file, destination, and privacy; do it before typing | Upload may wipe earlier text. |

- **Do uploads and re-rendering choices first,** then text. Blur after every rich-text field, and re-check tricky widgets after later edits.
- **A save-draft button may close the editor.** Expect to reopen and re-verify.
- **If a click does nothing or lands wrong,** wait for the layout to settle, locate the target again, and confirm from a screenshot.
- **Keep a steady pace.** A rapid burst of actions can trigger a human-verification check. Space out repeated actions (the pause is yours to adjust).

## 8. Verify after every fill

Compare each read-back with what you intended. For sensitive content, compare lengths or a redacted summary. If a value mismatches, retry once with a different method (keyboard input instead of a setter), verify again, and stop and report if it is still wrong.

- **Empty after reported success:** the app ignored a direct write.
- **Short by about one character per paragraph:** a single-line input dropped line breaks.
- **Short after blank lines:** the editor normalized whitespace; usually fine, note it.
- **Earlier field now blank:** a selection or upload re-rendered the form.

## 9. Verify, then submit once

**Ordinary edits.** Verify the fields, save, and reread them in the same visit. Do not repeat a fill that autosaves or changes state just to start over.

**Irreversible scripted submissions.** When it is safe to load the page twice, do a fill-only run first: fill, verify each field, save an after-state record and a full-page screenshot, and do not submit. A script can use a submit flag that is off by default. Inspect the screenshot. With approval, run again with the flag on, re-check the fields, click the final control once, and verify the receipt.

**Single-use pages.** If the page cannot safely be loaded twice (a one-time link, a session that expires, a form that may save partial entries), review the live form in place and submit once.

**Pre-submit readiness gate.** Submit only if all are true:

- [ ] Correct account, environment, and target item.
- [ ] Every required field is non-empty and values match intent.
- [ ] Dropdowns, dates, recipients, quantities, and attachments are correct.
- [ ] Checkout and summary pages show the details that matter (recipient, designation, plan); if a page hides one, confirm it another way.
- [ ] No validation errors or unsaved-change notices remain.
- [ ] The button is the expected one, and the final dialog has no option ticked that widens the action.

A confirmation request for an irreversible action should state the target, key values, audience, any cost (and whether it recurs), and what cannot be undone.

**Worked example (fictional).** An assistant fills a grant application for the fictional Harbor Lane Arts Collective on the fictional Northwind Foundation portal. The request covered preparing the application, not submitting it. Inspection finds a single-line title, a rich-text summary with a hidden sync input beside it, a category dropdown that re-renders the form, and a date picker. It picks the category and date first, fills the visible summary editor with keyboard input and blurs, then fills the title. Read-back shows the summary at 412 of 415 characters (collapsed blank lines, noted) and the title at 0 of 38; a keyboard retry gives 38 of 38. The page says entries cannot be edited later, so the assistant saves a screenshot and asks: "Ready to submit the Harbor Lane application under Community Arts, starting 1 March. It cannot be edited afterward. Submit?" After the yes, it reviews the live form once more, submits once, and records the reference number.

## 10. Confirm completion

A click is not proof. Look for a success message, a reference number, a new record, or a setting that persists after a safe reload.

- **Never replay a write with an unknown outcome.** Some apps show "something went wrong" after the work finished. Before retrying anything (a send, payment, move, or deletion), check the receipt and the live state: the destination, trash, or history.
- **Autosaved forms.** Wait for the saved indicator, then read the values back from a second view.
- **Results can be partial or approximate.** Lists may stop at a display cap, search may match only some details (titles but not file names, for example), and top hits may be a variant. Confirm each item on its own page, say when a list was capped, and never treat a missing search hit as proof of absence.
- **Use an independent channel** where possible: an API read, a public lookup, or the authoritative source.
- If you cannot confirm, say what you tried and what remains uncertain. Never report an attempt as a success.

## 11. Common failure patterns

| Symptom | Likely cause | Safe response |
|---|---|---|
| Fill reports success but field is blank, or earlier fields blank out | Direct write ignored; re-render from stale state | Keyboard-style input, blur after each fill, read back. |
| Field looks filled but validation says empty | Hidden sync field edited, or no real input event | Fill the visible editor; type and delete a character. |
| Tool crashes or the page closes mid-flow | Tool layer unstable for heavy work | Switch to a script. |
| Screenshot does not match what you did | Shared folder overwritten | Use a unique working folder; re-run the check. |
| Wrong account, permission denied, or task tab vanishes | Last-used profile, wrong account selector, missing role, or redirecting address | Select the profile directly, open the main address in a fresh background tab, re-verify; try the admin view if the action is admin-only. |
| Browser connection fails or drops | Profile not launched yet, tool signed out, or stale session after a login change | Retry once in the background, check login status, replace the old session; never restart the browser. |
| A step would pull a window to the front | Tool or page opens a visible window | Stop that step; find a background route or ask. |
| Tab freezes; clicks and screenshots time out | Native dialog or blocking pop-up | Reload; read the message safely or ask the user. |
| Clicks do nothing, or reads come back empty or cut off | Panel ignores input; layout shifted; output too large | Wait, re-locate, read a smaller section, undo stray changes. |
| Changes went live on click, or a feature added an ongoing cost | No confirmation step; per-item billing; unreviewed defaults | Treat as irreversible; confirm cost and scope before acting. |
| A human check appears mid-task | Actions too fast, or the site requires it | Slow down; hand the check to the user, then re-verify. |

## 12. Report and keep the procedure current

Inspect the pre-submit screenshot yourself in the tool. Summarize the outcome in one or two sentences, point to the screenshot and after-state record if the user may want them, and do not paste every field value inline. Never open a preview window the user did not ask for. Delete sensitive temporary files when done.

When a run reveals a reusable lesson, record it in your local copy without waiting to be asked. Prefer one table row (symptom, cause, fix) over new prose. Keep long recipes for one site in a separate reference note with a one-row pointer here, and keep dated incident notes in a log that normal runs do not read. Never record credentials or private data, and merge older entries into general principles as the document grows.

## Final audit checklist

- [ ] The user's named tool was used, or else the least invasive suitable route, with each capability checked once.
- [ ] Signed-in browser use was announced and kept to your own background tabs; focus, the active tab, and the clipboard were left alone.
- [ ] Account, environment, and target were verified before any write.
- [ ] Controls were inspected first and addressed by label, not position.
- [ ] Every change was read back, including autosaved values from a second view.
- [ ] The pre-submit gate passed, and consequential actions matched the user's approval; questions were limited to missing decisions or materially different consequences.
- [ ] Steps that need a person were requested with exact instructions, in as few requests as possible.
- [ ] No secret shown on a page ended up in a screenshot, log, or report.
- [ ] Success was confirmed with evidence, no write with an unknown outcome was replayed, partial results were flagged, and uncertainty was reported.

## Optional extras

**Connected browsers across profiles and devices.** If your assistant controls the user's browser through an extension, browsers from several profiles or computers may appear in one list, and their display names can reshuffle. Keep a small record of stable identifiers per device and profile, act only through one recorded for the device this session runs on, and treat a profile connected only elsewhere as not connected. For an unknown entry, have the user confirm from inside the right window, or use a read-only check you defined in advance, then verify the account and add it to the record. Reinstalling the extension can change an identifier; the account check catches this, so update the record. If a profile's window is open but never appears, its extension may be signed out or asleep; ask the user to wake it. If you keep a "verified" marker for a guard, tie it to the specific browser checked and create it only after the check passes.

**Repeated actions and carts.** Bulk shortcuts can silently do nothing, and per-item limits vary. Add items one at a time at a steady pace, then read the result back item by item. For libraries of photos or files, keep a list of what you have already handled so a rerun does not repeat a move.

**Clipboard, files, and paste.** Headless browsers often lack clipboard access, so embed values directly. Some upload buttons open a system file picker automation cannot drive; a small page-script override can attach the file input to the page instead, and an upload preview may need an explicit save. A simulated paste can behave differently from a real one. A real paste overwrites the user's clipboard and needs focus, so use it only when the user explicitly asks for that test.

**Native confirmation dialogs.** If a dialog freezes the tab, reload, override the page's confirm function to record the message and decline, then read it. Accept only the exact intended message.

**Batches.** Use separate tabs, each with the full brief, at a modest concurrency you choose. Background tabs may not render fully, so make an item render in place (for example, a fixed overlay) before capturing it, rather than bringing the tab forward. For many similar pages, reuse one compact extractor, work in small batches, and list dead or redirected addresses at the end.

**Apps without a full API.** Some apps expose editor or configuration state to page scripts; reading it can be faster than driving slow views, but it changes between versions. Validate edits first and apply them in one step so a failure cannot leave a half-edited autosaved draft. For slow dashboards, repeat the page's own read-only query over small windows and add up the results.

**Admin, schema, and shared objects.** Before deleting a field, changing a computed field or synced view, or moving an object to another workspace or organization, check what depends on it (access, billing, integrations, automations), record current settings, confirm, and spot-check afterward. Shared objects such as groups often split across views: creation in the admin console, membership and archives in the everyday app; turning on an archive or adding membership is its own change. Before removing members flagged as inactive, check invite dates, since "never active" can mean invited very recently, and confirm the list.
