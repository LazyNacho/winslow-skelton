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

## Deploy

**[`DEPLOY.md`](DEPLOY.md) is the full runbook** — it's authoritative, and the order of its steps
matters.

Short version: push to GitHub → connect the repo to Cloudflare Pages (no build command, output
directory `/`) → send `winslow-skelton.pages.dev` to compliance → attach the domain → remove the
pre-launch noindex guards.

### Pre-launch guards

The repo ships two, because Cloudflare only marks *preview* deployments `noindex` — the production
`pages.dev` URL is indexable by default:

- `_headers` — sends `X-Robots-Tag: noindex` on every path.
- `robots.txt` — set to `Disallow: /`, with the launch version commented out inside it.

**Both must be removed at launch** (step 7 of `DEPLOY.md`). Until then the site is reachable by
anyone with the link, but stays out of search results.
