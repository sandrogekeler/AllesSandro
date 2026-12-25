---
paths:
  - "**/*.{html,css,scss,svg}"
  - "**/*.{jsx,tsx,vue,svelte,astro}"
  - "**/*.md"
---

# Copy a user reads

On websites, in apps and in docs for users: say what the thing is, once. Docs
for developers (READMEs, agent docs, code docs, pull requests) may explain how
a part works and why.

- Say what the user can do, not how or why it works. Leave out numbers and
  limits, where it shows up, and anything a user expects anyway: "Export: Save
  the report as a PDF", not "Renders the report to an A4 PDF in under 2 s.
  Works with long tables". Give a reason only when asked or when the reader
  would otherwise get it wrong.
- Structure and emphasis come from layout and type: position, spacing, size,
  weight, a muted colour. A glyph or an accent colour never stands in for
  them: no separator between facts on one line (`·`, `•`, `|`, `/`, `–`), no
  arrow or code glyph on a label (`→ next`, `[i] about`, `>_ features`), no
  single word in a headline set apart by colour or italic. Two facts become
  two elements, or words: "Frangfurd" with "Pack 1.0.18" beneath it, not
  "Frangfurd · Pack 1.0.18".
- Where space alone groups, the gap inside a group is visibly smaller than the
  gap to the next group, and a heading sits closer to its own content than to
  what is above it. A border or background already groups: cards may sit closer
  together than their own padding. Rows and columns may differ, but each keeps
  one gap. Take gaps from the project's scale, keep their order on a phone and
  judge them in a screenshot.
- Decoration carries information or goes. A tag or pill marks only a status
  or a filter the user acts on. No border box or divider where spacing already
  groups or separates. No gradient, dither or ASCII art as background or
  filler. A few named colours, not a ladder of tints and opacities of one hue.
- A heading says what is there, not a slogan: "Scheduler", not "Automate
  everything", with no period. It stands alone: no eyebrow above it
  (`03 TRANSIT`), no subtitle beside it. Both say again what the heading
  says. A section is numbered only when the reader follows the sections in
  order or cites them by number ("Step 2 of 3"). A control that explains
  itself, like a search bar, stands alone too.
- Header facts are fixed per kind of page, and few. A fact that does not apply
  to every page of its kind does not belong in the header.
- A header fact's label is a plain noun, its value a number and unit: "Duration
  ~20 min", not "Takes about twenty minutes". The same fact carries the same
  label on every page.
- Limit line width only for running text. The box of a short line is as wide as
  its column, but the text is never sized to fill it. A heading that still
  wraps breaks between phrases. One or two words left alone on a line mean a
  shorter sentence.
- Never invent proof: user numbers, results, ratings, quotes, customer names or
  logos. Use only what the project or its owner provides and name the source in
  the pull request. With no source, leave it out of the page and list it there.
  Sample data in a demo or mockup may be invented if nobody could take it for a
  real customer or result.
