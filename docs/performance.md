# Performance

Measured with [PageSpeed Insights](https://pagespeed.web.dev/) on the home page, 28 November 2026.

| | Performance | Accessibility | Best Practices | SEO |
| --- | --- | --- | --- | --- |
| Mobile | 93–96 | 100 | 100 | 100 |
| Desktop | 97 | 100 | 100 | 100 |

Agentic Browsing passes both checks (2/2).

Mobile Performance was 87 before the changes below, with Largest Contentful Paint (LCP) at 4.1 s. It's now about 2.8 s.

## What made the difference

### 1. The hero photo loads first

WordPress gives `fetchpriority="high"` to the first large image on a page and `loading="lazy"` to images further down. Two things stopped that from working here:

- **The header logo took the priority.** The logo image block used the full 480px file, so WordPress treated the logo as the most important image. The block now uses the **Medium** (300px) size. It still displays at 190px, so it looks the same.
- **Images saved directly in the Front Page template get no loading optimisation on WordCamp.org.** Images inside template parts do. So the home page content moved into two template parts: **Home – Hero** and **Home – Sections**. The layout is identical (every section was measured before and after), and both parts are edited in the Site Editor like the header and footer.

Now the hero photo has `fetchpriority="high"` and every image below it has `loading="lazy"`.

### 2. Smaller hero file

The hero photo is a WebP (`wordcamp-kampala-2026-hero.webp`) instead of a JPEG. The saving is small, because WordPress regenerates each size at its own quality setting.

### 3. Photos were checked for compression

Every photo on the home page was compared with a high-quality WebP (quality 85). Together they'd shrink only from about 830 KB to 686 KB, because they were already well compressed. That's not worth re-uploading and re-linking about 20 images, and bigger savings would mean lowering quality. New photos should be uploaded as WebP, about 1600px wide.

The exception is the three "Uniquely Uganda" photo tiles (Visa, Getting there, Weather). Their photos are CSS backgrounds, so Jetpack doesn't resize or convert them, and PageSpeed flagged the passports photo (159 KB). On 2 December 2026 I made WebP versions (quality 86) from the full-size originals, sized for the tiles on a 2× screen: 800px wide for Visa and Weather, 1000px for Getting there, which is zoomed to 150% height. Together they went from 310 KB to 196 KB. They're the `*-tile.webp` files in `2026/12`.

### 4. Jetpack image delivery on, static files off

Jetpack → Performance & speed has two switches. Tested on 28 November 2026:

| Setting | Effect | Keep it |
| --- | --- | --- |
| Images from Jetpack's network | Photos in page content are served from `i0.wp.com` as WebP, from the server nearest the visitor. Nothing looks different and every image loads | **On** |
| Speed up static file load times | Core CSS and JavaScript come from `c0.wp.com`, a second server | **Off** (one server fewer). Its effect on the score was inconclusive: with it off, mobile scored both 90 and 79 |

Images inside template parts (the home page, header and footer) still come from the site itself, because Jetpack only rewrites images in page content. So neither switch changes the home page's images.

## What's left, and why it can't reach 100

The remaining points are lost to files the platform loads on every WordCamp site:

| PageSpeed item | Cause | Can I fix it? |
| --- | --- | --- |
| Render-blocking requests (~0.9 s) | Jetpack sharing and social-icon CSS, core block CSS | No: plugins and core are managed by WordCamp.org |
| Reduce unused JavaScript (~140 KB) | WordCamp and Jetpack scripts | No |
| Improve image delivery | Photos uploaded as JPEG | Yes: compress photos and upload WebP around 1600px wide |

### Fonts

Earlier runs flagged font display (~0.2 s), first on the theme's Manrope file and then, after the switch to Inter, on Anton and on Inter loading from `fonts.gstatic.com`. I fixed both on 2 December 2026:

- Every custom font (Anton, Inter, JetBrains Mono) is now a file on the site (`/2027/files/fonts/`), uploaded through the Font Library, so there's no second server to connect to.
- Each font face has `font-display: swap` in Global Styles, so text shows straight away in a fallback font.

The theme still declares Manrope and Fira Code, but browsers skip fonts no element uses. The home page now downloads only Anton and four Inter weights, all from the site. The next PageSpeed run had no font display warning and scored 97 on mobile (Largest Contentful Paint 2.3 s) and 99 on desktop.

If you add a font later, install it from the Font Library (it uploads the files) and set its display to swap.

Realistically, mobile tops out around 95–97 on this platform and desktop around 97–100.

## Reading the score correctly

- **The first test after a save is slow.** Saving a template, part or Global Styles clears the site's page cache, so the next visitor gets a freshly built page. A run straight after a save scored 71–79, and the same page scored 93–95 a minute later. Run the test twice and use the second result.
- **Mobile moves a lot between runs** even when nothing changed, because PageSpeed simulates a slow phone on a slow network and bases that on how fast the server answered during the run. On 28 November 2026 the unchanged home page scored 79, 90, 93, 95 and 96 on mobile, while desktop scored 100. In the 79 runs the real timeline still showed the hero photo painting after about 1.2 seconds. Run the test three times and use the middle score.

## Keeping it fast

1. Compress photos and size them for their slot before upload (see [seo.md](seo.md#images)).
2. Keep new home page content inside the **Home – Hero** or **Home – Sections** template parts, not directly in the Front Page template.
3. For the image at the top of a page, use a size close to how big it shows. A full-size file in a small slot can steal the priority from the real main image.
4. Delete media that's no longer used, and CSS for classes that are no longer used (see [maintaining.md](maintaining.md)).
