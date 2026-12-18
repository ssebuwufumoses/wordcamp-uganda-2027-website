# Page and post content

This folder holds the block markup of every **published** page and post on uganda.wordcamp.org/2027, exported from the live site. The site is the source of truth; these files are a copy so content changes have a history and can be restored.

| Path | What it is |
| --- | --- |
| `pages/<slug>.html` | One published page |
| `posts/<slug>.html` | One published post (the Call for … landing pages) |
| `index.json` | ID, type, slug, title, parent, template and excerpt of each item. Pages with no block content (Home, Blog) are listed with a note, because their template renders them |

Each `.html` file is exactly what the block editor's Code editor shows, so it can be pasted back into a page if needed.

## What is never stored here

Only content that is already public on the site goes in this folder. These stay out:

- Drafts, private, pending and password-protected items
- Attendees, form responses, ticket e-mails, coupons, sponsor invoices, reimbursement requests, and speaker, volunteer and organiser entries
- Comments
- Author usernames, e-mail addresses and IDs, which every WordPress export file includes
- Media library details (image metadata can hold photographers' phone numbers or camera data)

## Updating

1. In the dashboard, go to **Tools → Export**. Export **Pages** with status **Published**, then **Posts** with status **Published**. Never choose "All content".
2. Write each item's `content:encoded` to `pages/` or `posts/` by slug, and refresh `index.json`. Don't copy anything else from the export file.
3. Before committing, search the changed files for e-mail addresses, phone numbers, `wp-admin`, `preview=`, `nonce` and anything that looks like a key or token. Keep only what the public page already shows, such as the official report@wordcamp.org address on the Code of Conduct.
4. Delete the export files from your computer when you're done: they contain the authors' e-mail addresses.

Last export: 18 December 2026, 31 items (27 pages, 4 posts). Form recipient lists keep only the public uganda@wordcamp.org address.
