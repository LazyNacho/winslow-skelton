# Winslow Skelton Wealth Management — Website

Static site for **winslowskelton.com**. No build step — plain HTML/CSS, deployed on Cloudflare.

Sibling site to [overwatch-wealth.com](https://overwatch-wealth.com) — same structure and components, separate branding.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Home — hero, services overview, process, CTA |
| `services.html` | Full services detail |
| `about.html` | Team profiles (advisory + support) |
| `blog.html` | Insights index |
| `blog/midyear-outlook-2026.html` | Published LPL Research summary |
| `blog/sample-post.html` | Post template — copy for each new post |
| `links.html` | Client portal links (eMoney, AccountView, Wealth.com) |
| `schedule.html` | Meeting request form (Formspree) |
| `disclosures.html` | Draft LPL disclosures |
| `css/style.css` | All styling — brand colors in `:root` |
| `assets/favicon.svg` | Logo mark / favicon |
| `assets/og-image.png` | Social share card (1200×630) |

## Brand

| Token | Value | Use |
|---|---|---|
| `--navy` | `#0f2e4c` | Primary — buttons, links, CTA band, avatars |
| `--navy-dark` | `#0a2038` | Button hover |
| `--navy-tint` | `#e9f0f6` | Avatar and tag backgrounds |
| `--brass` | `#b08542` | Decorative only — rules, top bar, bullets (3.3:1) |
| `--brass-ink` | `#8a6428` | Text-safe brass — eyebrows, roles (5.3:1) |
| `--brass-tint` | `#f6efe3` | Service icon tiles |
| `--bg-alt` | `#f8f7f4` | Warm off-white section background |

Type: **Source Serif 4** for headings and the wordmark, **Inter** for body and UI — both loaded from Google Fonts.

All colors live in `:root` at the top of `css/style.css`. Change them there to retheme the whole site.

## Before launch — required steps

1. **LPL compliance review.** Submit the full site to LPL for advertising/website approval before going live. Draft disclosure language is marked `[PENDING LPL COMPLIANCE REVIEW]` — replace with approved language, and list your registered states on `disclosures.html`.
2. **Form endpoint.** `schedule.html` currently posts to the *same* Formspree form as the Overwatch site (`mdarrkly`). Create a second Formspree form so submissions from the two sites are distinguishable, then swap the ID in the form `action`. (The hidden `_subject` field already says `winslowskelton.com`.)
3. **Headshots.** Replace the `.avatar` initials divs on `about.html` with `<img>` tags.
4. **Real blog posts.** Copy `blog/sample-post.html` for each post; add a card on `blog.html`.

## Deploy to Cloudflare Pages

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → connect this Git repo (or drag-and-drop the folder).
2. No build command, no framework preset. Build output directory: `/`.
3. Project → **Custom domains** → add `winslowskelton.com` and `www.winslowskelton.com`. Since the domain is already in your Cloudflare account, DNS records are created automatically and HTTPS is issued.
4. Future updates: push to the connected repo, or re-upload changed files.

`wrangler.jsonc` is included if you'd rather deploy with `npx wrangler deploy` as a Workers static-assets project.
