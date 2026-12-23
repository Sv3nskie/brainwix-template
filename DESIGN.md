# Magazine article page — design handoff

Reference: editorial luxury-magazine article page (Tatler Asia style). Placeholder brand "Aurelia"; replace masthead, copy, images, author. `index.html` is a static, responsive implementation (inline styles, no build step). Port it to your framework/components as needed.

## Fonts (self-hosted, `fonts/`)
Same typefaces as the Tatler Asia reference. Both are commercial and must be licensed; the CSS already points at the files below (see `fonts/README-Tatler-fonts.txt`). Until they are added, pages render the bundled free stand-ins Instrument Serif (for Austin) and Archivo (for GT America, condensed width for nav/buttons), then Cormorant Garamond / Jost.
- Display/headlines: Austin (Commercial Type) 400, Semibold 500-700 for masthead (masthead 84px / -0.04em; H1 40/54px, -0.01em; H2 32/42px; newsletter title 34px); Austin Italic for pull quotes
- Nav, buttons, tags, labels: GT America (Grilli Type) 400/500, uppercase, 15-17px; buttons use GT America Compressed Medium
- Body: GT America Regular 400, 18/34px; bold standfirst 700; drop cap 700, 136px

## Colors
- Primary navy #0A2E4E (masthead, headings, nav, drop cap, standfirst bar, pull-quote rule, link text, primary/outline buttons, footer bg); body text #484848, meta/captions #6b6b6b (4.5:1 on white)
- Borders #d9d9d9 (rules), #cfcfcf (cards), #bdbdbd (inputs/tags)
- Secondary gold #B6A25D (link underlines, list markers, card labels, button hover)
- Footer bg #0A2E4E, footer text #fff / #d6d6d6
- Image placeholders #e8dfd3 / #eadfd0

## Layout
- Page fluid; hero/curated container max 1230px (24px side padding); article column max 826px (780 content)
- Header: masthead row (22px top pad), nav row 76px high, 9% side padding, 1px bottom rule
- Title block max 960px centered: breadcrumb → H1 (mt 22) → byline row (mt 30) → hero (mt 38), aspect 1182/700, caption 14/20
- Article (mt 48): "In a rush?" card 430px wide (14px tan left edge, shadow 0 3px 8px rgba(0,0,0,.18)); newsletter card floats right 300px, 1px border, 40/24/28 padding, stacks under 820px
- Standfirst bold 18/34, then 110x14 tan bar (mt 24, mb 30), drop-cap first paragraph, paragraphs 28px gap
- Inline figures full column width, aspect 777/500, caption 14/20 with bold "Above"
- Sections after body: H2 + numbered tips, "Now read" (top rule, 3 underlined links), tag outlines, author block (96px circle), "Curated for you" 5-col grid gap 14 (square tiles), black footer (links, socials, store buttons, copyright + back to top)

## Notes
- Sections below the first fold are inferred (source was behind a sign-up wall), so verify styling if you need an exact match.
- Images are picsum.photos placeholders; all copy is lorem ipsum. See README.md for GitHub Pages deployment.
