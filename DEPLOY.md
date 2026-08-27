# Deploying winslowskelton.com

Static site, no build step, hosted on Cloudflare Pages. The domain `winslowskelton.com` is already
registered in your Cloudflare account, which makes the DNS side automatic.

`overwatch-wealth.com` is untouched by any of this — the two sites are separate Pages projects on
separate domains in the same account.

**Order matters.** Steps 1–4 put the site online at a `pages.dev` URL that is deliberately kept out
of search results. Step 5 is the LPL compliance review. Only steps 6–7 attach the real domain and
open the site to search engines. Don't reorder them.

---

## Before you start

- A GitHub account with access to `LazyNacho` (you).
- The Cloudflare account that holds `winslowskelton.com`.
- Optional: the GitHub CLI (`gh`). Everything below also works through the web UI.
- **On Windows, use the PowerShell variants of the shell commands.** PowerShell has no `grep`, and
  `curl` there is an alias for `Invoke-WebRequest` rather than real curl — so the checks call
  `curl.exe` and pipe to `Select-String`. In Git Bash, use the macOS/Linux variant instead.

---

## 1. Push the repo to GitHub

This folder is already a git repository with its history intact. From inside it:

```bash
# with the GitHub CLI
gh repo create LazyNacho/winslow-skelton --private --source=. --push
```

Or manually — create an empty repo named `winslow-skelton` on github.com (no README, no
.gitignore, no licence), then:

```bash
git remote add origin https://github.com/LazyNacho/winslow-skelton.git
git push -u origin main
```

Keep the repo **private** until compliance has signed off.

---

## 2. Create the Cloudflare Pages project

**The dashboard no longer has a "Workers & Pages" nav item.** Cloudflare is merging the two
products, so the sidebar now shows Workers only and Pages is reached through a link inside the
Workers create flow. Both still work; Pages is the one this repo is configured for.

1. Go straight to [dash.cloudflare.com/?to=/:account/workers-and-pages](https://dash.cloudflare.com/?to=/:account/workers-and-pages).
   The deep link survives the nav reshuffle.
2. **Create application**. On that screen, look for **"Looking to deploy Pages? Get started"** —
   it's a small link near the bottom. Click it, then **Connect to Git**.
3. Authenticate with GitHub, pick `LazyNacho/winslow-skelton`, then **Install & Authorize**
   (a private repo needs the Cloudflare GitHub app installed on it).
4. **Begin setup**, then fill in:

   | Field | Value |
   |---|---|
   | Project name | `winslow-skelton` |
   | Production branch | `main` |
   | Framework preset | None |
   | Build command | *(leave blank)* |
   | Build output directory | `/` |

5. **Save and Deploy.** The first build takes well under a minute — there's nothing to compile,
   Cloudflare just uploads the files.

You now have `https://winslow-skelton.pages.dev`.

---

## 3. Confirm the site is not indexable yet

The repo ships two pre-launch guards, because Cloudflare only adds `X-Robots-Tag: noindex`
automatically to *preview* deployments — **the production `pages.dev` URL is indexable by default.**

- `_headers` sends `X-Robots-Tag: noindex` on every path.
- `robots.txt` is set to `Disallow: /`.

Check the header actually landed:

```powershell
# PowerShell (Windows) — no grep, and `curl` is an alias for Invoke-WebRequest
curl.exe -sI https://winslow-skelton.pages.dev | Select-String x-robots-tag
# expect: x-robots-tag: noindex
```

```bash
# macOS / Linux / Git Bash
curl -sI https://winslow-skelton.pages.dev | grep -i x-robots-tag
```

If that prints nothing, the `_headers` file didn't deploy — confirm it's at the repo root and that
the build output directory is `/`.

Also confirm the repo internals aren't being served:

```powershell
# PowerShell
curl.exe -s -o NUL -w '%{http_code}' https://winslow-skelton.pages.dev/.git/config
# expect: 404
```

```bash
# macOS / Linux / Git Bash
curl -s -o /dev/null -w "%{http_code}\n" https://winslow-skelton.pages.dev/.git/config
```

A `200` there means your commit history is public. Stop and fix `.assetsignore` before going
further.

Note that "not indexed" is not "not public". Anyone with the link can open a `pages.dev` URL. That
is fine for a compliance reviewer; it is not a place to put anything confidential.

---

## 4. Click through it once yourself

Open every page and check the things a deploy can break: the header mark and favicon render, the
Google Fonts load (headings should be Source Serif, not Times), the client-portal links on
`links.html` open, and the form on `schedule.html` submits.

---

## 5. Send it to LPL compliance

Send `https://winslow-skelton.pages.dev`. What they will be looking at, and what still needs their
input:

| Where | What's outstanding |
|---|---|
| `disclosures.html` | Draft language throughout; the registered-states sentence is a placeholder |
| Every page footer | `[PENDING LPL COMPLIANCE REVIEW]` marker in the last disclosure paragraph |
| `blog/midyear-outlook-2026.html` | `[Insert LPL tracking number per compliance review.]` |

Apply their edits, commit, push. Each push redeploys in seconds, so you can iterate with them on
the same URL.

---

## 6. Attach the domain

Only once compliance has approved.

1. Pages project → **Custom domains** → **Set up a domain** → `winslowskelton.com`.
   Cloudflare creates the CNAME for you because the zone is already in your account.
2. Repeat for `www.winslowskelton.com`.
3. Leave the zone's SSL/TLS mode on **Full (strict)**. Pages serves a valid certificate.

### Send www to the apex

Serving identical pages on both hostnames splits your SEO. The repo's `og:url` tags and
`sitemap.xml` both assume the apex is canonical, so redirect `www` to it:

Zone `winslowskelton.com` → **Rules** → **Redirect Rules** → **Create rule**:

- **If** — Hostname equals `www.winslowskelton.com`
- **Then** — Dynamic redirect, status **301**, expression:
  `concat("https://winslowskelton.com", http.request.uri.path)`

If you'd rather make `www` canonical, flip the rule *and* update `og:url` in all nine pages plus
`sitemap.xml`.

---

## 7. Open it to search engines

This is the step that's easy to forget. Two edits, one commit:

1. **Delete `_headers`.**
2. **Replace `robots.txt`** with the launch block that's commented out inside it:

   ```
   User-agent: *
   Allow: /

   Sitemap: https://winslowskelton.com/sitemap.xml
   ```

```bash
git rm _headers
# edit robots.txt
git commit -am "Launch: allow indexing"
git push
```

Then verify the guard is gone:

```powershell
# PowerShell
curl.exe -sI https://winslowskelton.com | Select-String x-robots-tag   # expect: no output
curl.exe -s  https://winslowskelton.com/robots.txt                     # expect: Allow: /
```

```bash
# macOS / Linux / Git Bash
curl -sI https://winslowskelton.com | grep -i x-robots-tag
curl -s  https://winslowskelton.com/robots.txt
```

Finally, submit `https://winslowskelton.com/sitemap.xml` in Google Search Console.

---

## 8. The rest of the launch checklist

Not blockers for deploying, but the site isn't finished without them.

| | Item | Notes |
|---|---|---|
| ☐ | **Second Formspree form** | `schedule.html` posts to form ID `mdarrkly` — the *same* form as overwatch-wealth.com, so meeting requests from both sites land in one inbox. Create a second form at [formspree.io](https://formspree.io) and swap the ID in the form's `action`. The hidden `_subject` field already says `winslowskelton.com`, so you can tell them apart in the email body meanwhile. |
| ☐ | **Headshots** | `about.html` uses initials in `.avatar` divs. Replace with `<img>` tags. |
| ☐ | **Insights backlog** | Four of five cards on `blog.html` are placeholders pointing at the post template. Publish real posts or trim the grid. |

---

## Updating the site later

Push to `main`; Cloudflare rebuilds automatically. Every push to any *other* branch gets its own
preview URL — which is the clean way to send a proposed change to compliance without touching
production. Those preview URLs carry `noindex` automatically.

### Rolling back

Pages project → **Deployments** → find the last good one → **Manage deployment** → **Rollback**.
Instant, and it doesn't touch your git history.

### Deploying without Git

`wrangler.jsonc` is included if you'd rather push directly:

```bash
npx wrangler deploy
```

That publishes as a Workers static-assets project rather than a Pages project, using the
`assets.directory` setting already in `wrangler.jsonc`. It's the fastest way to get the site up if
the dashboard is fighting you, and it doesn't need the GitHub push to have worked. `_headers` is
honoured on this path too, so the noindex guard still applies — but run the step 3 check to
confirm, rather than assuming.

The trade is that you lose deploy-on-push. You can connect the repo later and keep the same
project.

Pick one path and stay on it — running both against the same domain will fight over the DNS
record.

### Why `.assetsignore` matters here

`assets.directory` is `./`, the repo root, and Wrangler does not document any automatic exclusions.
Without `.assetsignore` a deploy would publish `.git` — your entire commit history, readable by
anyone — along with the README and this file. `.assetsignore` (same format as `.gitignore`) is in
the repo root and excludes them. If you ever change the deploy layout, check it still covers `.git`.

`_headers` is deliberately *not* excluded. It would be publicly readable either way and contains
nothing sensitive, and excluding it risks the noindex rule silently not applying.

---

## What's shared with the Overwatch site

**Shared:** page structure, component classes, copy skeleton, the Formspree account, the client
portal links (eMoney / AccountView / Wealth.com), and the team's contact details.

**Not shared:** brand tokens, fonts, logo, favicon, social card, page titles and meta descriptions,
and the hero and CTA copy that carried the Overwatch "watching over you" metaphor.

A change to shared structure has to be made in both repos. If that becomes a chore, the next step
is pulling the header and footer into a template and generating both sites from one source — but at
two sites and nine pages, copying the change is still cheaper than building that.
