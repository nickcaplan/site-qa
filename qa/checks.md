# Checks for every site

## Widths, text size and themes
- Phone widths 320 and 390, tablet 768 and desktop 1280 to 1440.
- Enlarged text at 200%. For sites with fixed pixel fonts, doubling the root font size is not a true 200%, so note what was actually exercised.
- Every theme the site supports (FOA has Day and Night).
- **Pass:** no sideways scrolling, no clipped or overlapping text, no mid-word breaks, no unreachable controls, no console or page errors, no failed requests. A deliberate wrap that matches the design is a note, not a finding.
- Test the exact breakpoint pixel as well as either side of it, for example 767 and 768. A classic scrollbar takes its width out of the media-query width and only appears once the page is tall enough to scroll, so a streamed page can restyle a header after first paint. A control that changes size or position during load is a finding, and the fix must hold in an engine with classic scrollbars (WebKit), not only where scrollbars overlay.
- Pairs of buttons keep equal widths, labels stay centred and icons keep a shared edge.

## Design review: phone and desktop
Nick's rule, 30 December 2026. Every UI verdict carries two design lines of its own, one for phone and one for desktop, judged on full-page screenshots at the widths below. They are separate from the overflow, clipping and console checks above, and a verdict cannot pass without both. Report the numbers, not an impression: items per row, measured edges, gaps in pixels, and what was compared against.

### Phone (320 and 390)
- **Content on landing:** the first screen shows the page's subject and the first real content, with no more than one heading level above it, and the list or cards start on that screen.
- **Empty rows and wasted space:** no control alone on a row with nothing beside it, no blank or empty-looking control such as a filter button with no value in it, and no band of space that carries nothing.
- **Gaps:** spacing between related blocks is deliberate and consistent. A sentence floating in a wide gap is a finding.
- **Links:** no naked underlined text used as a link. Use a button, a card, or an icon with an arrow.
- **Hierarchy:** one dominant element, and every other element at least a step below it in size, weight or colour.
- **Density:** at least three items of the primary list on the first screen, or the site's documented minimum.

### Desktop (1280, 1440 and wider)
- **Stranded cards:** no card, tile or list item left alone on a row with empty space beside it. A last row of one is a finding; the columns are rebalanced.
- **Uneven rows:** cards in a row share a height, and their internal rows line up with their neighbours'.
- **Wasted space:** the layout uses the width it has for more information, not wider margins.
- **Alignment and shared edges:** headings, labels, values, buttons and cards share left and right edges. A stray 2px is a finding.
- **Hierarchy:** one dominant element per screen and a consistent step below it. No secondary label is larger or heavier than the thing it labels.
- **Consistency with sibling pages:** the same control type keeps the same size, weight, icon and position across the site. Compare the changed control with the same control on two other pages before passing.

**Pass:** both lines checked on full-page shots at each width, with the comparison stated. A design finding blocks the pass even when the layout does not overflow and the console is clean.

## Stable controls (Nick's rule)
No control may change size, shape or position between its states (idle, hover, focus, pressed, on and off, paused and running, open and closed, loading, error). Check by measuring each control in each state at 320, 390 and 200% text.
- Text labels: judge the centre line and height.
- Buttons and containers: judge position and full size.
- **Pass:** nothing moves or resizes. Any change blocks a pass, even if it looks fine.

## Button labels and trailing icons
Nick's rule, 27 December 2026.
- A pill or CTA button with a trailing icon centres its label between the button's left edge and the icon. Centring the label and icon together as a group fails, because the label then sits right of the space it should occupy.
- The icon keeps real space from the right edge: about 1rem on desktop, and never tight against the curved edge on a phone.
- Exceptions: plain text links such as a footer "Say hello"; list rows and cards whose arrow sits at the far edge; cookie banner controls, which keep their own pattern.
- Measure in the browser: the label's centre against the midpoint of the left edge to the icon's left edge, the gap from the label's right edge to the icon, and the icon's gap to the right edge. Report the numbers, not an impression. Ignore visually hidden text inside the button, such as "(opens in a new tab)": it inflates the label range and can hide a real imbalance.
- **Pass:** the label centre is within about 2px of that midpoint, the label never reaches the icon, and the icon's right gap is at least 16px on a phone.
- Button icons always sit on the right of the label. A leading icon on a button or a button-styled link is a finding; the exceptions above are the only ones.
- The icon carries the same visual weight as the label. A faint or muted arrow that leaves the label looking off-centre fails even when the geometry passes, which is how a measured-passing arrow was rejected on 27 December. Compare the rendered button against its before image before passing it, and say what you compared.
- Each site's repository carries a regression test that fails when a left-side icon returns. Add it with the fix, not later.

## Interaction
Use keyboard only through the main journeys; focus is visible and returns sensibly after menus and dialogs close. Try repeated clicks, back and forward mid-flow, deep links and stale saved state. Respect reduced-motion.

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
