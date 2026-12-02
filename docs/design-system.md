# Design system

The look is a dark editorial style built on the colours of the Uganda flag: black, yellow and red. Light "paper" sections give the eye a rest between dark bands.

All values below come from Global Styles ([`src/styles/global-styles.json`](../src/styles/global-styles.json)).

## Colour palette

| Slug | Name | Hex | Use |
| --- | --- | --- | --- |
| `accent` | Uganda Yellow | `#FCDD00` | Primary buttons, highlights on dark backgrounds |
| `uganda-red` | Uganda Red | `#DE0000` | Decorative accents, flag details |
| `uganda-red-text` | Uganda red (text) | `#B80000` | Red text on light backgrounds (passes contrast where `#DE0000` doesn't) |
| `ink` | Ink | `#0A0B0D` | Main text, dark sections |
| `paper` | Paper | `#F4F4F1` | Site background |
| `base` | Base (near-white) | `#F4F5F2` | Text on dark |
| `muted` | Muted (text on dark) | `#C9CBD0` | Secondary text on dark |
| `faint` | Faint (eyebrow on dark) | `#8A8C92` | Small labels on dark |
| `surface` | Surface (dark card) | `#14161C` | Cards on dark sections |
| `surface-2` | Surface 2 (raised dark) | `#0E0F12` | Raised dark cards |
| `line` | Line (dark hairline) | `#2A2B30` | Borders on dark |
| `muted-dark` | Muted Dark (text on light) | `#34343A` | Secondary text on light, link hover |
| `line-light` | Line Light (hairline) | `#DAD9D3` | Borders on light |
| `white` | White | `#FFFFFF` | Cards on light sections |

Rules of thumb:
- Yellow is for things on dark backgrounds. On white or paper, yellow text fails contrast, so use ink with a yellow shape behind it instead.
- Use `uganda-red-text` for red text, never `uganda-red`.

## Typography

| Role | Font | Size | Where it's set |
| --- | --- | --- | --- |
| Headings H1, H2 | **Anton** (custom font, weight 400) | Set per section | Global Styles → Typography → Elements |
| Display text (prices, big numbers, tier and city names) | Anton | Set per block | Block settings |
| Main menu | Anton | Theme default | Block settings: Navigation block in the header template part |
| Headings H3–H6 | **Inter** | H3: `large` preset (18px on phones to 22px on desktop), weight 800, line height 1.3 | Global Styles → Typography → Elements |
| Body text | **Inter** 400 | `medium` preset (16px on phones to 18px on desktop), line height 1.65 | Global Styles → Typography |
| Small text (labels, eyebrows, meta, tags) | Inter | `small` preset (14px) | Block settings |
| Buttons | Inter 500 | `small` preset (14px) | Global Styles → Blocks → Button |
| Code | **JetBrains Mono** 400 | Theme default | Global Styles → Blocks → Code, Preformatted |

Anton is a tall condensed display face. It's used in capitals for headings and short labels only, never for paragraphs.

Inter and JetBrains Mono are installed in the Font Library from the Google Fonts collection and activated in Global Styles. The theme's own fonts (Manrope, Fira Code) are no longer used anywhere.

Rules for text size:
- Body text has no size of its own in block settings, so it always follows the Global Styles body size. Set a size on a paragraph only when it is meant to differ, such as an intro paragraph.
- Nothing is smaller than 14px.
- Sizes use the theme's presets (`small`, `medium`, `large`), so they can be changed in one place.

## The pattern artwork

The official WordCamp Uganda pattern artwork, a graphic design by Kasirye Arthur, runs as a thin band in three places. It's an image, not a WordPress block pattern:

- under the home page hero ("Pattern edge (hero)")
- under the page hero on every inner template ("Pattern edge (page hero)")
- at the top of the footer ("Pattern edge (footer)")

It's a Group block with class `wcu-pattern-edge`, a 24px minimum height and the pattern image as a repeating background, all set in block settings. The image is a lightweight PNG (411×48) rendered from the official SVG onto paper colour `#F4F4F1`. The same band appears at the bottom of the social share image.

The pattern artwork itself is not in this repository.

## Breakpoints

These are the widths the CSS responds to. Core block breakpoints (600px, 782px) are used where possible.

| Width | What changes |
| --- | --- |
| ≤ 360px | Smallest phones: ticket quantity stacks, compact cards, icon badges move above their label, buttons may wrap onto two lines |
| ≤ 599px / 600px | Phone layout, header search spans the header |
| ≤ 781px | Columns stack (WordPress core breakpoint) |
| 600–1199px | Menu button instead of the full menu |
| 782–1320px | Tighter header spacing so menu, search and ticket button fit |
| ≥ 1200px | Full menu |

Some components respond to their own width rather than the screen width, using container queries:

| Component | When | What changes |
| --- | --- | --- |
| Cards with an icon badge | Card narrower than 250px | The badge moves above its label or title |
| Latest news cards | Card narrower than 335px | The Uganda-shaped photo sits on top and the text follows below it, in ink on the page background. Wider cards keep the text inside the map outline |

The site is checked down to **240px** wide.

## Motion

Animations respect `prefers-reduced-motion`. Decorative motion (button shine, confetti, card hovers) is switched off for people who ask for less motion.

## Known exceptions

- **`!important`:** three declarations remain, all on news cards with a photo, and they only apply while the text sits on the photo (wide cards). WordPress preset text colour classes use `!important` themselves, so they can only be overridden the same way.
- **Fonts in CSS:** fonts are set in Global Styles. The CSS only names a font where there is no Site Editor setting for it, and always through the Global Styles font variables, never a font name:
  - Anton on the CampTix price cell and on numbered travel steps.
  - Inter on small labels that sit inside an Anton element and would otherwise inherit Anton: the ticket table labels on phones and the stop numbers on the About page. Also on the + and × buttons of the organiser cards.
  - Everything else in plugin output (Jetpack forms, CampTix) uses `font-family: inherit`, so it follows the body font from Global Styles.
- **Overlay on news photos:** the featured image block's 70% ink overlay keeps white text readable on the photo. When a news card stacks (narrow cards), the text is no longer on the photo, so the overlay is hidden there. The block setting itself is unchanged.
- **Colours in CSS:** colours from the palette are written as palette variables (`var(--wp--preset--color--ink)` and so on), so changing the palette in Global Styles updates them too. Hex values that remain are shades that aren't in the palette, such as overlay tints.
