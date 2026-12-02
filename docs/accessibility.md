# Accessibility

The target is **WCAG 2.2 AA**.

## What's in place

- **Contrast:** colours are chosen in pairs that pass AA. Yellow is only used on dark, red text uses `uganda-red-text` (`#B80000`). The menus mark the current page with an ink dot, because yellow on white fails the 3:1 contrast needed for non-text elements.
- **Text size:** body text is 16px on phones and 18px on desktop, with a line height of 1.65. Nothing on the site is smaller than 14px. Sizes are in rem, so text grows with the visitor's browser setting.
- **Focus:** every link, button and form control has a visible focus outline, including the CampTix form and the header search.
- **Keyboard:** menus, the search toggle, FAQ items and organiser drawers all work with the keyboard. Drawers use `details`/`summary`, which browsers make keyboard-accessible.
- **Touch targets:** ticket form controls are 48px tall.
- **Reduced motion:** all decorative animation is off under `prefers-reduced-motion: reduce`.
- **Decorative art:** stamps, confetti, the pattern artwork band and icons are decorative and hidden from assistive tech.

## Small screens

The site is checked down to **240px** wide. Every page and post is checked at 240px, 390px and desktop width: nothing scrolls sideways and no text or button is cut off. At 240px the logo, menu button, search and ticket button still fit in the header, and the ticket table doesn't overflow. On very small screens, icon badges move above their text and buttons may wrap onto two lines. The sponsorship comparison table scrolls sideways inside its own box on phones, which is intended.

## How to check a change

1. Use one H1 per page and keep headings in order.
2. Give every content image alt text. Leave alt empty on decorative images.
3. Tab through the page from the top. Every interactive element should show focus and be reachable.
4. Zoom to 200%. Nothing should overlap or be cut off.
5. Check new colour pairs with a contrast checker.
6. Turn on reduced motion in your operating system and reload.
7. Resize to 240px.
