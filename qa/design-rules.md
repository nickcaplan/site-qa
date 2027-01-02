# Design rules register

Every piece of Nick's design feedback becomes a row here. New feedback is not finished until it has a row, and the row says where the rule is enforced and what proves it: a named automated check, an existing gate, or review only with the rubric.

The feedback is recorded as a paraphrase with its date and screen, not as a quotation: these repositories are public and the conversations are private.

## How to use this

- Builders read the rule before building. Reviewers check every row against the changed screens, and say which rows they checked.
- **Test** means an automated check fails when the rule is broken. The check name is the `--check` name in `screen-rules.mjs`.
- **Review** means a person looks at the rendered page. The rubric is given, so two reviewers reach the same verdict.
- A row with neither a test nor a rubric is a gap. Add one before claiming the rule.
- The "Enforced" column describes the scope of the rule, not the coverage of this repository's gate. What the gate actually covers today is stated under "Running the checks" below.
- Where a row and a product overlay disagree, the stricter applicable rule wins. If two cannot both be followed, hold the work and settle it (see the shared QA checklist).
- These rules add to the existing gates (stable controls, wrapping, Slopstrap, stale dates, PR screenshots). They do not replace them.

## Register

| # | Rule | Where it came from | Enforced | Check |
|---|------|--------------------|----------|-------|
| 1 | One fact once per screen: a date, title, summary card or name appears once. Expanding shows only what was hidden. | 27 Dec 2026, a dated list screen: the date repeated in the header and again on every row. 19 Nov 2026: a name repeated next to its logo. 23 Dec 2026: expanding repeated the line it expanded. | Every screen | `duplicate-fact` + review |
| 2 | One freshness line: "Last updated", and it is the last thing on the page. No real time, no line. | 27 Dec 2026: a "last checked" label was rejected, and had been raised before. 22 Dec 2026: no warning banner for stale data, just "last updated" at the bottom. | Every screen | `last-updated` |
| 3 | Nothing to show, nothing rendered: no empty panel, no expand control for content that does not exist. | 23 Dec 2026: an expand control with nothing behind it. 24 Dec 2026: an empty section should take little space. | Every screen | `empty-panel` (advisory) + review |
| 4 | UI dates use ordinals: 27th Dec, not 27 December. | 12 Dec 2026: dates read "1 December", which he reads as an American convention; he asked for 1st, 8th. | Every screen | `ordinal-dates` |
| 5 | No control alone on a row; filters sit with the title; opening a menu or filter never moves the content. | 27 Dec 2026: a lone "Filter: All events" control. 22 Dec 2026: filters pushed the content down. 24 Dec 2026: opening a filter must not shift the page. | Every screen | `single-control-row` (advisory), `filter-shift`, + review |
| 6 | One dominant element per screen, and the hierarchy is consistent below it. | 27 Dec 2026: hierarchy again, the screen did not read well. 18 Dec 2026: hierarchy is a basic rule he expects every time. | Every screen | Review only: hierarchy rubric |
| 7 | One style and position per control type, across pages and sites. | 18 Dec 2026: apps should share the same principles rather than one having fat cards and another sleek ones. 24 Dec 2026: filter icons and drop-downs identical everywhere. | Every screen | Review only: consistency rubric |
| 8 | Phone density: more content, less card. No fat cards, no outlined boxes round quiet controls. | 18 Dec 2026: cards too fat with white space; on a phone he wants to see as much as possible. 21 Dec 2026: the page read as cramped. 23 Dec 2026: too boxed. | Every screen | Review only: density rubric |
| 9 | Desktop is its own layout and uses the width. | 22 Dec 2026: desktop had not been thought through. 24 Nov 2026: always check desktop. 24 Dec 2026: do a desktop pass. | Every screen | Review only: desktop rubric |
| 10 | Focus ring for keyboard navigation only, never after a pointer click. | 23 Dec 2026: a product-specific exception was recorded; product-specific exceptions live in that product's overlay, not here. | Public sites; product-specific exceptions belong in the product overlay | `focus-pointer` |
| 11 | External links open in a new tab. | 19 Dec 2026 and 22 Dec 2026: a site-wide rule, raised twice. | Every screen | `external-new-tab` |
| 12 | A favicon on every site. | 16 Dec 2026: standing rule. | Every site | `favicon` |
| 13 | One-word CTAs. | 21 Dec 2026: keep CTAs to one word, as with Status or Maps. | Every screen | `cta-word-count` (advisory) |
| 14 | No underlined text links; use an icon, an arrow or a proper CTA. | 21 Dec 2026: an icon, an arrow or a proper CTA. 20 Dec 2026: underlined words read as old-fashioned. | Every screen | `underlined-links` (advisory) |
| 15 | X, not "Close". | 23 Dec 2026: X rather than Close, the same on every site. | Every screen | `close-label` |
| 16 | One filter icon, no "Filters" label; the chosen value says what is filtered. | 23 Dec 2026: one standard filter icon everywhere, and never label a filter as a filter. | Every screen | `filter-label` |
| 17 | No "demo" or "test" wording in any UI, outside a product's own staging build. | 11 Dec 2026: no app should say test or demo in its interface. | Every screen; a product's staging build is exempt | `demo-wording` |
| 18 | No decorative pulsing, blinking or status dots; a countdown or status is stated in words. | 29 Dec 2026: a pulsing dot beside a countdown, which reads as decoration rather than information. | Every screen | Review only: decoration rubric |
| 19 | A button's icon follows its words: the icon sits immediately after the label and the two are centred together, the icon is never left of the label, never wraps onto a line of its own, and never crowds the right-hand edge. | 27 Dec 2026, two mock-ups of the same button: the second was chosen, replacing the earlier lane rule that centred the label between the left edge and a far-right icon, and it was restated the same day as a standing rule with a sweep across the sites. | Every screen; the exceptions are text links, list rows and cards whose arrow sits at the far edge, and cookie banners | Review only: button icon rubric, plus each site's regression test |
| 20 | A phone view on a project card shows the whole phone screen at its own proportions, big enough to read, in the same theme as that card's desktop shot, and clear of the card's headline and name. | 27 Dec 2026, project cards on a portfolio site: the phone view was too small to read, one card showed its phone in the opposite theme to its desktop shot, and only one card had a phone view at all. | Every site with project cards | `phone-inset` + review |
| 21 | A card image is a capture of a working page and shows what the card is meant to show: no broken images, no cookie banner, no wrong crop. Loading is not enough. | 27 Dec 2026, a card image shipped showing a failed page with broken-image icons and a cookie banner over the content. | Every site | Review, plus each site's own card-image parity test |
| 22 | Every menu, dropdown, dialog, expanded row and filter panel is opened and captured at 320, 390 and desktop before a release passes, and the capture paths go in the release evidence. | 31 Dec 2026: a menu shipped detached from its trigger and overlapping the card below, after the page-level checks had passed it. | Every site | `interactive-state` + review |
| 23 | Revealing everything at once leaves what it revealed on screen: the reader does not scroll to find it, and the page does not jump under them. | 31 Dec 2026, the quiz: "Reveal all 5" put the five answers below the fold, so revealing them meant scrolling. | Every screen with a reveal-all or expand-all control | `reveal-all-in-view` |
| 24 | An overlay is judged in its open state, and it is sized to what it holds: a menu or dialog is looked at open on the screen, overlays the page rather than reflowing it, and carries no band of empty space around a small box. | 31 Dec 2026, the quiz share menu: the checks passed the pages loading but never looked at the menu open, and it overlapped the card below. The replacement started as a wide box with a band of empty space, and he asked for "a little modal". | Every screen with a menu, popover or dialog | Review only: open-state rubric, plus open-state screenshots on every UI verdict |
| 25 | The palette is the site's own, not another product's house style. | 31 Dec 2026, the quiz read as another assistant's default: warm terracotta on deep green. He picked brass instead. | Every site | Review only: palette rubric, plus Slopstrap 17 for neon |
| 26 | No copy announces that a post is new: no "New post" opener, no "new!" or "just posted" label. A post is new because it has gone out. | 2 Jan 2027, a story slide: its top line announced that the post was new instead of naming what the slide was showing. | Every post caption, every story frame, and page copy | Review only: newness rubric |
| 27 | A screenshot in a slide carries the frame of the device it came from: a phone frame around a mobile capture, a browser frame around a desktop capture. | 2 Jan 2027, a story slide for the clubs page: the mobile capture sat in a plain rounded box, so it read as an image of a page rather than a phone. | Every story slide, carousel slide, and any page that shows a screenshot | Review only: device-frame rubric, plus the slide generator's own assertion where slides are built from HTML |
| 28 | A slide carries one instance of the brand mark, big enough to read at story size and placed in the layout rather than dropped in a corner; a third mark, counting any inside a capture, is a finding. | 2 Jan 2027, a story slide: the mark sat small and separate above the headline, the size of a favicon over a display headline. | Every story frame and deck slide | Review only: brand-mark rubric |
| 29 | History, audit trails and lists of replaced or superseded content are collapsed by default, and the heading that opens them carries a count; only the record collapses, never the current content. | 2 Jan 2027, the studio page: the notes, the versions and the pictures a post had replaced all opened in full, so the page showed its audit before its content. | Every page with a history, audit trail or list of replaced content | Review only: collapsed-record rubric |
| 30 | A field whose values are a known set is a styled picker listing them, never a free-text box. | 2 Jan 2027, the studio's New post dialog: the account was a text box although the studio knows every account it posts to. | Every form and dialog | Review only: field-type rubric |
| 31 | Hint text in a field is unmistakably a hint, or there is none: an empty field looks empty at a glance, and no example reads as a filled-in value. | 2 Jan 2027, the studio's New post dialog: the title's example text read as a value already typed in. | Every form and dialog | Review only: placeholder rubric |

Already covered by existing gates, so not repeated here: stable controls between states, wrapping and mid-word breaks, no em dashes, the 17-item Slopstrap checklist, past events shown as upcoming, and before-and-after PR screenshots.

## Rule detail

### 1. One fact once
Pass: each visible date, content title and summary appears once at the tested width. The page header's date counts as the one date; a day heading under it says "Today" rather than repeating it. A summary card that repeats rows already on the screen is removed, with its badge. A badge carries state the row does not otherwise say ("Happening now"), never a copy of the row's own label.
Named exceptions, kept narrow and in the site overlay: a sticky header repeating the page title, a legend key, a sponsor logo whose name is not repeated as text.

### 2. One freshness line
Pass: the only freshness wording on the page is "Last updated <time>", it is the final content element, and it is not in the header. "Last checked", "Checked at", "As of", "Updated" and similar are findings. With no real timestamp, show nothing: "time unavailable" is a finding.
A trailing copyright or charity line after it is allowed.

### 3. Nothing to show, nothing rendered
Pass: no visible panel, card or section with no content; no expand control where there is nothing more to show; an empty state is a short line, not a bordered box.

### 4. Ordinal dates
Pass: UI dates read "27th Dec", "Sunday 27th December", "1st January". "27 December" and "December 27" are findings. Machine-readable `<time datetime>` values are unaffected.

### 5. Controls and rows
Pass: every button, filter or search control shares its row with the group it belongs to. A filter sits with the title or with the other tools. When the group genuinely does not fit, the whole group wraps together, never one orphan. Opening a filter, menu or disclosure does not move the content below it by more than 1px; menus overlay, they do not push.
A control may be alone only where it is the row's whole purpose: a form's single submit, a dialog's single action.

### 6. Hierarchy rubric (review at 390 and 1440)
- Name the one element that dominates the screen. It must be the page's subject, not a section label.
- Every other element is at least one step below it in size, weight or colour. Two elements at the same level must not be styled differently.
- No secondary label is larger or heavier than the element it labels.
- The first screen at 390 shows the page's subject and the first real content, with no more than one heading level above the content.

### 7. Consistency rubric
- The same control type has the same size, icon, weight and position on every page of the site, and across sites where the shared pattern applies.
- Compare the changed control with the same control on two other pages before passing.
- A quiet control is not boxed, outlined or filled differently from its siblings.

### 8. Density rubric (review at 390)
- The primary list shows at least three items on first load, or the page's documented minimum.
- No card spends more than about a third of its height on empty space.
- No bordered or filled box around a quiet label or a single short value.
- Enlarged text may reduce the item count; it may not clip, overlap or hide a control.

### 9. Desktop rubric (review at 1440)
- The desktop layout is designed, not the phone layout stretched: it uses the width for more information (columns, side-by-side detail, visible metadata), not wider empty margins.
- Body text stays within a readable measure (about 75 characters).
- Compare the first screen at 1440 with the first screen at 390: desktop shows more, not the same list wider.

### 10. Focus rings
Public sites: the ring appears when a control is reached by keyboard and not after a pointer click. A product that needs an exception records it in its own overlay; the exception is not applied to public sites.

### 18. No decorative motion
Pass: nothing on the screen pulses, blinks or carries a status dot to draw the eye. A countdown, an open or closed state and a live status are written in words or shown with a static marker; motion is reserved for something the reader caused, such as a transition after a tap.
A dot that only repeats a word already beside it is a finding; so is a pulse used to make a quiet element look alive.

### 19. Button icon
Pass: the icon follows the label on the same line, separated by about a word space, and the label-plus-icon group is what reads as centred in the button. The icon is never to the left of the label, never on a line of its own, and never so close to the right-hand edge that a pill's rounded end touches it.

Review it on the rendered button at 320, 390 and 1440, in every theme the site supports, in idle, hover, focus and pressed states. Compare the gap from the icon to the button's right-hand edge with the button's own padding: an icon closer to the edge than the padding fails. At enlarged text the label wraps and the icon stays with its last line. A faint or muted icon fails even when the geometry passes.

Exceptions: text links, list rows and cards whose arrow sits at the far edge, and cookie banners.

### 20. Phone views on cards
Pass: the phone screen is shown whole, in its own proportions, at a size where its content can be read, in the same theme as that card's desktop shot, and it does not cover the card's headline or its name. A cropped or stretched phone is a finding, and so is a phone inset smaller than 25% of its card at phone width or 15% of it on desktop.
The `phone-inset` check measures the rendered proportions against the image's own (a 2% tolerance) and the phone's share of its card against those two minimums. Theme and what the phone actually shows are review.

### 21. Card images
Pass: every card image has been opened and looked at, not merely loaded. No broken-image icon, no cookie banner, no half-loaded page, and the crop shows what the card is meant to show. Each site pins this with its own card-image parity test, which compares the rendered card against a committed reference and fails when the image drifts from it.

### 22. Interactive states
Pass: every control that opens something, whether a menu, dropdown, dialog, expanded row, filter panel or a native `details`/`summary` disclosure, is opened and looked at at 320, 390 and desktop. The open state stays inside the viewport, adds no horizontal scroll, is not clipped, and what opened closes with Escape: a dialog, menu or listbox that stays open after Escape is a finding.

The `interactive-state` check opens up to six of them per route in priority order, including a native `details`/`summary` disclosure, captures one screenshot per state per width into `--shots` (default `/tmp/screen-rules-shots`), and fails when a control will not click, when an open state runs past the viewport, adds horizontal scroll, is a clipped dialog, or cannot be captured. A menu, listbox or dialog still open after Escape is reported, because the page is then measured through it. A control that opens nothing visible is a note, not a pass: capture it with whatever harness forces the state and name that capture in the evidence.

What the open state looks like is review. The captures are the evidence; a passing static check, a unit test or a design intention is not.

### 23. Reveal all stays in view
Pass: a control that reveals everything at once (Reveal all, Show all answers, Expand everything, Open all) leaves the first newly revealed item on screen without the reader scrolling, and the page does not jump: the scroll position is the same before and after the click. The control itself stays where it was.
A reveal that adds its content below the fold, or that scrolls the page to reach it, is a finding. So is a reveal that only works after the reader has already scrolled to the end.
Where the revealed content cannot fit on one screen, the first item must still be visible and the rest must follow it in place, not in a second screenful appended elsewhere.
An answer that is still hidden, transparent or inside a closed container has not been revealed, and does not count as content in view. A control that reveals nothing visible at all is itself a finding: the reader pressed it and got nothing.
The `reveal-all-in-view` check clicks every reveal control on the route, re-reading each control's expanded state at the moment of the click so a section a global reveal has already opened is not clicked again and read as broken. It waits for the page to settle rather than for a fixed time, and reports a scroll, a distance below the fold, a control it could not click, or a reveal that showed nothing. Content revealed inside a closed dialog is out of scope; that is rule 24.

### 24. Open overlays, sized to their content
Pass: every menu, popover and dialog is opened and looked at on the screen before a verdict, not just the page it sits on. When open, it overlays the page rather than pushing the content below it (rule 5), it does not cover the thing it acts on, and it is sized to what it holds: a dialog around a comment box and one button is a small centred box, not a full-height panel with a band of empty space above and below.
A menu that detaches from its own control, a box that overlaps the card below it, and a box whose empty space is larger than its content are all findings. Screenshots of the open state belong in the verdict, at 320 and 390.

### 25. The palette is the site's own
Pass: the colours were chosen for this subject and this organisation, and they do not reproduce another product's house style. Warm terracotta or orange on a deep forest green reads as an assistant's default, and so does purple, indigo or cyan neon (Slopstrap 17). The name the palette would be described by should not be another company's.
Judge it on the rendered page at 390 and 1440 in every theme, next to the brand's own material. A palette that was replaced must be checked across the share card, the favicon and the print artefacts, not only the page.

### 26. No announcing that a post is new
Pass: the copy leads with the thing itself, whether that is the quiz, the page, the event or the offer, and nothing in the caption, the frame or the page says the post is new. "New post", "New!", "Just posted", "Fresh from the blog" and the like are all findings, wherever they sit.
A post is new because it has gone out, so the line spends the most valuable space on something the reader already knows. The fix is to cut the announcement, not to move it lower down.
Judge it on the copy as it will be published: the caption text and each frame's own words, read in order. Where the same wording appears in page copy, the same test applies by reading the rendered page.

### 27. Device frames on screenshots
Pass: every screenshot sits inside a frame that matches what it shows. A mobile capture gets a phone frame: proportional rounded corners, a thin bezel, and the notch or island of the capture's own device, with the capture filling the screen area and nothing stretched. A desktop capture gets a browser frame: a title bar with a tab strip or traffic lights, square top corners, the capture inside at its own proportions.
Fail: a bare image, a plain rounded rectangle, a frame whose proportions do not match the capture, a capture cropped by its frame, or a shadow heavy enough to read as a sticker.
Judge it at the size the slide is read. At 390 wide on a phone the frame must still read as a phone or a browser, not as a smudge of corner radius.

### 28. Brand mark weight on a slide
Pass: a slide carries one instance of the brand mark, at a size that reads at story size, and the mark sits in the layout rather than being dropped in a corner. A screenshot inside a device frame may show the mark again where it is part of the honest screen; a slide never shows the same logo more than twice counting the capture.

Count the marks on the rendered slide, not in the design file: the slide's own mark, plus every mark visible inside any capture it holds. A third instance is a finding. The fix is to recapture the screen at a scroll position where the page's own header or footer is out of shot, not to paint over or crop the capture.

Above a headline, a mark that measures less than an eighth of the slide's width is a finding. At story size the shape has to be recognisable and the name inside it readable, or large enough to sign the page with. A mark the size of a favicon over a display headline is not branding, it is a smudge.

Judge it on the rendered slide at story size, 390 to 540 wide on the reader's screen, in the theme the slide uses, next to the brand's own material. Story frames and deck slides are both in scope, and a carousel counts as one deck.

### 29. History and audit stay collapsed
Pass: history, audit trails and lists of replaced or superseded content are collapsed by default, and the heading that opens them carries a count. What the page shows first is the current content; the record of how it got there is one deliberate click away.

A screen that opens with every revision, note or replaced picture listed in full spends the reader's attention on the audit instead of the work. The count is what says a record exists without making anyone read it: "History (12)", "Notes (3)", "Pictures replaced (2)".

Only the record collapses, never the current content: a section that hides the thing the page is for behind a disclosure is a finding. When it opens, it opens where it sits, and the revealed list follows the same rules as any other revealed content (rule 23).

Judge it on the rendered page with the sections closed, at 320, 390 and 1440: the current content is visible, each record section shows its name and its count, and nothing is expanded on first load. Opening one is a state worth a screenshot in the verdict.

### 30. A field with a known set is a picker
Pass: a field whose values are a known, finite set is a picker or select listing those values, styled like the form's other controls, with the label shown in the option where the value has a label and a handle. A free-text box is for values the app cannot list.

A text box asks the person to remember and retype something the app already knows, and it lets in a value the app cannot use. Where the set is genuinely open, such as a title or a note, free text is right; where the app holds the accounts, the formats or the authors, the field offers them.

Judge it on the open dialog: every field whose values are a fixed set is a picker, each option reads as the thing it selects, and the chosen value is visible before the form is submitted.

### 31. A hint never reads as a value
Pass: an empty field looks empty at a glance. Hint text is either absent or visibly quieter than a value, so nobody has to click into the field to find out whether something is filled in. Where the field's own label already says what to put there, the hint goes.

An example sitting in the value colour reads as something already entered, and the reader has to test the field to find out. The label above the field is the instruction; a second instruction inside it is a place for a value to hide.

Judge it on the open dialog at 320, 390 and 1440, in both themes: every empty field reads as empty without clicking, and nothing inside a field could be mistaken for typed content.

## Running the checks

`screen-rules.mjs` reads the rendered page in a real browser. It needs Playwright, so copy it into a repository that already has `playwright` or `@playwright/test`, or set `NODE_PATH`.

```
node qa/screen-rules.mjs --base http://127.0.0.1:8000 --routes /,/coming-up/ --width 390 --width 1440
node qa/screen-rules.mjs --base https://www.example.org --routes / --json --fail-on advisory
```

- Exit code 0 when nothing at or above `--fail-on` was found, 1 when something was, 2 when the run could not happen.
- `--check` runs one check; `--allow` names text that may legitimately repeat.
- `--same-site` names this site's own public origin, so a link to it is not treated as external when the page is served from a local origin.
- `filter-shift` and `focus-pointer` interact with the page (click, Tab) and restore it afterwards.
- Its own test is `screen-rules.test.mjs`: a faulty fixture must trip every check, and a clean fixture must produce none.

## What this repository's gate covers

The routes listed in `qa/screen-rules-site.mjs` (`ROUTES`), at 390 and 1440, run against the built site on every pull request. Screens behind a sign-in or an in-page state are not covered yet; widening the route list is follow-up work, and needs a decision about how those states are produced.

## Adding a row

1. Add the row with a paraphrase of the feedback, its date and the screen. Keep the rule's strength; do not make it stricter or weaker than what was said, and do not quote the conversation.
2. Write the test first where the rule can be checked mechanically. Prove it fails on the faulty fixture and passes on the clean one.
3. Where it cannot, write the rubric so the verdict does not depend on taste.
4. Name the row in the PR or review that introduces it, and say which rows the change was checked against.
