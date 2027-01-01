# Checks for every site

## Widths, text size and themes
- Phone widths 320 and 390, tablet 768 and desktop 1280 to 1440.
- Enlarged text at 200%. For sites with fixed pixel fonts, doubling the root font size is not a true 200%, so note what was actually exercised.
- Every theme the site supports (FOA has Day and Night).
- **Pass:** no sideways scrolling, no clipped or overlapping text, no mid-word breaks, no unreachable controls, no console or page errors, no failed requests. A deliberate wrap that matches the design is a note, not a finding.
- Test the exact breakpoint pixel as well as either side of it, for example 767 and 768. A classic scrollbar takes its width out of the media-query width and only appears once the page is tall enough to scroll, so a streamed page can restyle a header after first paint. A control that changes size or position during load is a finding, and the fix must hold in an engine with classic scrollbars (WebKit), not only where scrollbars overlay.
- Pairs of buttons keep equal widths, labels stay centred and icons keep a shared edge.

## Design review: phone and desktop
Nick's rule, 30 December 2026. Every UI verdict carries two design lines of its own, one for phone and one for desktop, judged on full-page screenshots at the widths named below. They are separate from the overflow, clipping and console checks above, and a verdict cannot pass without both. Report the numbers, not an impression: items per row, measured edges, gaps in pixels, and what was compared against.

Where a page has no list, cards or grid, such as a form, an article or a single-record page, the lines about them are marked not applicable with the reason and the rest are judged as usual. Not applicable is a stated outcome in the verdict, never a silent pass.

### Phone (320 and 390)
- **Content on landing:** the first screen shows the page's subject and the first real content, with no more than one heading level above it, and the list or cards start on that screen.
- **Empty rows and wasted space:** no control alone on a row with nothing beside it, no blank or empty-looking control such as a filter button with no value in it, and no band of space that carries nothing.
- **Gaps:** spacing between related blocks is deliberate and consistent. A sentence floating in a wide gap is a finding.
- **Links:** no naked underlined text used as a link. Use a button, a card, or an icon with an arrow.
- **Hierarchy:** one dominant element, and every other element at least a step below it in size, weight or colour.
- **Density:** at least three items of the primary list on the first screen, or the site's documented minimum. A page with no list or cards says so, and this line is not applicable.

### Desktop (1280, 1440 and 1920)
- **Stranded cards:** no card, tile or list item left alone on a row with empty space beside it. A last row of one is a finding; the columns are rebalanced.
- **Uneven rows:** cards in a row share a height, and their internal rows line up with their neighbours'.
- **Wasted space:** the layout uses the width it has for more information, not wider margins.
- **Alignment and shared edges:** headings, labels, values, buttons and cards share left and right edges. A stray 2px is a finding.
- **Hierarchy:** one dominant element per screen and a consistent step below it. No secondary label is larger or heavier than the thing it labels.
- **Consistency with sibling pages:** the same control type keeps the same size, weight, icon and position across the site. Compare the changed control with the same control on two other pages before passing.

**Pass:** both lines checked on full-page shots at each named width, 320 and 390 for phone, 1280, 1440 and 1920 for desktop, with the comparison stated. A design finding blocks the pass even when the layout does not overflow and the console is clean.

## Stable controls (Nick's rule)
No control may change size, shape or position between its states (idle, hover, focus, pressed, on and off, paused and running, open and closed, loading, error). Check by measuring each control in each state at 320, 390 and 200% text.
- Text labels: judge the centre line and height.
- Buttons and containers: judge position and full size.
- **Pass:** nothing moves or resizes. Any change blocks a pass, even if it looks fine.

## Button labels and trailing icons
Nick's rule, 27 December 2026: where a button carries an icon, the icon follows the words and the two are centred together. It supersedes the earlier lane rule, which centred the label between the left edge and an icon pinned near the far right, including on buttons already live. He set it as a standing rule the same day, that the icon always sits on the right-hand side, and asked for a sweep across the sites.
- On a button or CTA that carries an icon, the icon sits immediately after the words with a normal small gap, and the label and the icon are centred together as one group.
- The icon is always on the right of the label. A leading icon on a button or a button-styled link is a finding.
- The icon carries the same visual weight as the label. A faint or muted arrow that leaves the button looking unbalanced fails even when the geometry passes.
- The icon never wraps onto a line of its own; at enlarged text the label wraps and the icon stays with the last line.
- An icon never crowds the right-hand edge of its button, even where the group is centred and the label is short. Judge it against the button's own spacing, as a look-at-the-rendered-button item rather than a measured threshold.
- Exceptions: plain text links such as a footer "Say hello"; list rows and cards whose arrow sits at the far edge; cookie banner controls, which keep their own pattern.
- Measure in the browser: the gap from the label's right edge to the icon (a normal word space, not a lane), and the centre of the label-plus-icon group against the button's centre. Report the numbers, not an impression. Ignore visually hidden text inside the button, such as "(opens in a new tab)": it inflates the label range and can hide a real problem.
- **Pass:** the group centre is within about 2px of the button centre, the gap to the icon is small and consistent with the button's own spacing, the icon is fully on the same line as the label, and no icon sits left of a label.
- Compare the rendered button against its before image before passing it, and say what you compared. Each site's repository carries a regression test that fails if a left-side icon returns or the icon breaks away from its label.

## Overlays and dialogs
Every menu, popover and dialog is opened and judged on screen before a verdict, not only the page it sits on. At 320 and 390, with the overlay open:
- it overlays the page: the content below it does not move (rule 5), and it does not cover the control that opened it or the item it acts on;
- it is sized to what it holds: a box around a short comment field and one action is a small centred box, with no band of empty space larger than its content;
- it closes by its X, by Escape and by tapping outside, and focus returns to where it came from.
**Pass:** open-state screenshots at both widths, plus the measured box and the gap between it and the content behind it. A page-load check is not an open-state check.

## Reveal-all controls
Where a screen offers Reveal all, Show all answers, Expand everything or Open all, click every one of them at 320 and 390 and judge what is left on screen. The first newly revealed item must be visible without scrolling, and the page must not jump. An answer that is still hidden or transparent has not been revealed, and a control that reveals nothing visible at all is a finding in its own right. `reveal-all-in-view` clicks each control, re-reads its expanded state at click time so an already-open section is not clicked again, waits for the page to settle, and reports a scroll, a distance below the fold, a control it could not click, or a reveal that showed nothing.

## Interaction
Use keyboard only through the main journeys; focus is visible when a control is reached by keyboard and absent after a pointer click on public sites, and returns sensibly after menus and dialogs close. The private Dashboard has no keyboard focus at all (Nick, 21 and 23 December 2026); do not apply that to public sites. Try repeated clicks, back and forward mid-flow, deep links and stale saved state. Respect reduced-motion.

## Links and content
- Every internal link, anchor, image, document and audio file resolves. Redirect chains end somewhere useful.
- External links: check the target and that it opens, but only read the link itself when the site refuses automated visits.
- No placeholder or TBC text, stale dates, expired events shown as upcoming, or pages that contradict each other. Report inconsistencies; never invent replacement facts.
- Copy rules: British English, plain hyphens only, no Oxford commas (FOA copy rules in `AGENTS.md`).

## Dependencies and security
- Run the production dependency audit in each repo (omit dev dependencies). **Pass:** no high or critical findings, and nothing new since the last run.
- Check the security headers on the live site. Missing headers are known items per site (see `known-items.md`): report a change, not the standing gap.

## Page speed
Compare like for like (phone, then desktop; cold, then warm). Flag a measured slowdown against the last run or a pre-merge baseline. If there is no baseline, say "unmeasured", not "no impact".

## Screen rules

Seventeen checks cover sixteen rules automatically (thirteen blocking, four advisory); rules 6 to 9, 18, 24 and 25 are review-only with a rubric.

Run the shared checks against the built site on every pre-merge gate, on the changed routes:

```
node qa/screen-rules.mjs --base http://127.0.0.1:8000 --routes /,/changed-page/
```

Report its findings with the other evidence, and say which routes and widths were covered. A rule the check cannot judge is a review item, not a pass.
