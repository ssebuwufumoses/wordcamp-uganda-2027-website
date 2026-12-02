# Components

Each component is made of normal core blocks. A `wcu-` class in the block's **Advanced → Additional CSS class(es)** field connects it to its styles in [`custom.css`](../src/styles/custom.css). Size, colour and spacing stay in the block settings, so they can be edited without CSS.

To find a component's CSS, search `custom.css` for its class name or its section comment.

## Site-wide

| Component | Classes | What it does |
| --- | --- | --- |
| Header | `wcu-site-header`, `wcu-mainbar`, `wcu-brand`, `wcu-mainnav` | Sticky header with logo, menu, search and ticket button |
| Ticket button | `wcu-header-cta`, `wcu-ticket-cta` | Ticket-stub button with side notches and perforation. Shine on hover/focus only |
| Header search | `wcu-header-search` | Core Search block, button-only. When it opens, the menu steps aside and the bar takes its place, so it never pushes the ticket button. On phones the open bar spans the header |
| Menu current page | core Navigation | In the dropdowns and the mobile overlay, the current page is marked with an ink dot, centred on the text (yellow fails contrast on white) |
| Pattern band | `wcu-pattern-edge` | Thin strip of the official pattern artwork under heroes and above the footer |
| Page hero | `wcu-page-hero`, `wcu-crumbs` | Dark hero with breadcrumbs on inner pages. Uses the featured image when there is one |

## Home page

| Component | Classes | What it does |
| --- | --- | --- |
| Hero | `wcu-hero-cover`, `wcu-hero-copy`, `wcu-hero-ghost` | Small "WordCamp Uganda 2027" label (the page's only H1), then the big headline (H2), date pill "12–13 March 2027", venue line, the #WCUG hashtag, ticket and secondary buttons. Lives in the **Home – Hero** template part (see [performance.md](performance.md)) |
| The two days | `wcu-days-grid`, `wcu-day-card`, `wcu-stamp`, `wcu-stamp-photo` | Two postage-stamp cards with perforated edges and a postmark (decorative) |
| Get involved | `wcu-way-mosaic`, `wcu-way`, `wcu-way-meta`, `wcu-way-link` | Photo mosaic. The whole card is the link |
| Uniquely Uganda | `wcu-uniq`, `wcu-uniq-grid`, `wcu-uniq-tile`, `wcu-uniq-photo`, `wcu-uniq-link` | Travel tiles (visa, invitation letter, arrival, health, weather). Two per row on tablet, one on small phones |
| Sponsor logos | `wcu-sponsor-logos` | Rows of three logos. Height is capped per logo so wide and tall marks look balanced. Greyscale, colour on hover. The section has no button of its own: the sponsor call to action lives in Get involved |
| Latest news | `wcu-news`, `wcu-news-card`, `wcu-news-photo` | Query Loop of the newest posts. Cards with a photo are cut to the outline of Uganda, with the text inside the outline. Narrow cards (under 335px, on phones and small grids) stack: the map-shaped photo on top, the text below. Same cards on the blog page and archives |

## Content pages

| Component | Classes | What it does |
| --- | --- | --- |
| FAQ | `wcu-faq` | Core Details blocks styled as an accordion, with a jump list on the FAQ page |
| Travel guides | (section "Travel guides") | Numbered steps, key-value lists, sticky side card |
| Guide cards | `wcu-guides`, `wcu-guide`, `wcu-guide-num`, `wcu-guide-more` | Linked cards with an icon badge top left, the guide number top right, and a "Read guide" chip. The whole card is the link. Rows balance themselves: 2 or 4 cards make pairs, 3 or 6 make rows of three, 5 make three and two |
| Tip cards | `wcu-tip` | Short tips with an icon badge beside the label |
| Fact cards | `wcu-fact` | "Good to know" facts on Venue & Travel, with an icon badge beside the label |
| Venue card | `wcu-venue-card` | Dark card with the venue name, address and a "Get directions" button to Google Maps |
| Contributor Day teams | `wcu-team` | Table-shaped cards with an icon badge beside the team name |
| Roles, topics, formats | `wcu-role`, `wcu-topic`, `wcu-format` | Contributor Day roles, volunteer areas, talk topics and talk formats, each with an icon badge |
| Add-ons | `wcu-addon` | Sponsor add-ons with an icon badge beside the title |
| Sponsorship packages | (section "Sponsorship packages v2", "Compare table") | Package cards with a ticket tear-line, add-on cards and a comparison table that scrolls sideways on phones. The top card's "★ Top package" label (`wcu-pill`) hangs from the card's top edge, so every card starts with the same "Package · slots" row and the titles line up. On cards narrower than 260px it drops back into the flow. With two columns (tablet), the odd last card is centred |
| Sponsors page | `wcu-sponsor-grid` | WordCamp Sponsors block shown as an open logo wall that matches the home page |
| Organizers | `wcu-team-section`, `wcu-org-*` | Team grid. The + on each tile opens a centred profile card made with `details`/`summary` (no JavaScript), see below |
| Single organizer | `wcu-pass`, `wcu-pass-stage` | Profile shown as an event pass |
| Blog cards | `wcu-post-grid`, `wcu-post-card`, `wcu-post-meta` | News archive cards |

## Organizer profile card

Each organiser tile is a core Details block (`wcu-org-pop`). Opening it shows the profile as a card in the middle of the screen.

- **Backdrop:** the page dims behind the card. There is no blur, because a blurred page is tiring to look at.
- **Closing:** the × sits on the card's own top-right corner (44px, with a white ring so it shows over any photo). Clicking the dimmed page also closes it.
- **Size:** `--wcu-card-w` and `--wcu-card-top` set the card's width and distance from the top. The × uses the same two values, so it always lands on the card's corner.
- **Photo fills the card:** the WordCamp avatar block writes a fixed `width:512px` on the photo frame. `min-width:100%` on `.wcu-drawer-photo` overrides it without `!important`, so the photo always spans the card.
- **No scrolling inside the card:** on smaller screens the photo shrinks first and the bio is capped (7 lines, 5 under 640px high, 3 under 520px, 2 under 420px). On very short screens (phones in landscape) the photo and the small "Organizing team" label are hidden. "View full profile" is always visible.
- **Tested at:** 1920×1080, 1536×735, 1366×768, 1280×600, 1024×768, 768×1024, 414×896, 375×667, 360×640, 320×568, 740×360 and 667×375.

## Decorative motifs

These carry the event's "travel" theme. All are decorative: they're hidden from screen readers or drawn in CSS, and motion is off with reduced motion.

- **Postage stamp:** perforated frame and postmark (The two days, letter cards)
- **Passport stamp:** tilted stamp (`wcu-btn-badge`)
- **Boarding pass:** notched stub with perforation
- **Ticket notch:** side notches on cards that carry the pattern artwork

## Icons

Icons are [Lucide](https://lucide.dev/) SVGs (ISC licence), stored as CSS custom properties (`--wcu-icon-*`) and drawn with CSS `mask`, so they take the colour set in CSS.

### Icon badge

Most cards show an icon in a round badge: a black circle with a yellow icon, or a yellow circle with a black icon on dark cards. One system serves every card type.

To give a card an icon, add two classes in **Advanced → Additional CSS class(es)**:

1. On the card (the Group block): `wcu-ic-<name>`, for example `wcu-ic-plane`.
2. On the label or title the badge sits beside: `wcu-badge`. On a dark card, add `wcu-badge--dark` as well.

Guide cards are the one exception to step 2: their number paragraph carries `wcu-guide-num`, which shows the badge on the left and the number on the right.

To change an icon, change the `wcu-ic-<name>` class. The badge itself has no setting to change.

Available names: `access`, `alert`, `award`, `book`, `briefcase`, `bug`, `bus`, `calendar`, `camera`, `car`, `cash`, `chat`, `clipboard`, `clock`, `code`, `coffee`, `compass`, `cpu`, `droplet`, `eye`, `filecheck`, `globe`, `grad`, `handshake`, `heart`, `help`, `key`, `laptop`, `lock`, `mail`, `megaphone`, `mic`, `news`, `palette`, `pen`, `phone`, `pin`, `plane`, `plug`, `pulse`, `shield`, `smile`, `stamp`, `star`, `target`, `ticket`, `trending`, `userplus`, `users`, `video`, `weather`, `zap`.

### Why not the core Icon block

WordPress 7.0 added a core Icon block, which would be the native way to do this. I didn't use it, because it only offers the 89 core WordPress icons, and many of the icons this site needs (plane, bus, coffee, microphone, graduation cap, code) aren't among them. Registering extra icons needs a plugin or theme code, which WordCamp.org doesn't allow (see [platform-limits.md](platform-limits.md)). If WordCamp.org adds a way to register custom icons, these same icons can move into Icon blocks.
