# Deploying winslowskelton.com

Everything below assumes the domain `winslowskelton.com` is already in your Cloudflare account
(it is) and that `overwatch-wealth.com` stays exactly as it is. The two sites are separate
Cloudflare Pages projects on separate domains in the same account — nothing here touches Overwatch.

---

## 1. Push the repo to GitHub

This folder is already a git repository with one commit on `main`.

```bash
# with the GitHub CLI
gh repo create LazyNacho/winslow-skelton --private --source=. --push

# or manually: create an empty repo named winslow-skelton on github.com, then
git remote add origin https://github.com/LazyNacho/winslow-skelton.git
git push -u origin main
```

Keep it private until LPL compliance has signed off.

---

## 2. Create the Cloudflare Pages project

1. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick `LazyNacho/winslow-skelton`, production branch `main`.
3. Build settings — leave everything empty:

   | Field | Value |
   |---|---|
   | Framework preset | None |
   | Build command | *(blank)* |
   | Build output directory | `/` |

4. **Save and Deploy.** You get a `winslow-skelton.pages.dev` URL in about 30 seconds.

**Use the `.pages.dev` URL for the compliance submission.** It's a real, shareable URL that isn't
attached to your domain and isn't indexed, so LPL can review the live site before anything points
at `winslowskelton.com`.

---

## 3. Attach the domain

Once compliance approves:

1. Pages project → **Custom domains** → **Set up a custom domain** → `winslowskelton.com`.
2. Repeat for `www.winslowskelton.com`.

Because the zone is already in your Cloudflare account, Cloudflare writes the CNAME records and
issues the certificate itself. No manual DNS. Propagation is usually a minute or two.

### Pick one canonical hostname

Serving the same pages on both the apex and `www` splits your SEO. Send one to the other with a
redirect rule — Cloudflare dashboard → the `winslowskelton.com` zone → **Rules** → **Redirect Rules**
→ **Create rule**:

- **If** — Hostname equals `www.winslowskelton.com`
- **Then** — Dynamic redirect, 301, expression `concat("https://winslowskelton.com", http.request.uri.path)`

That makes the apex canonical, which is what the `og:url` tags and `sitemap.xml` in this repo
already assume. If you'd rather make `www` canonical, flip the rule *and* update those two.

### SSL/TLS

Leave the zone on **Full (strict)**. Pages serves a valid certificate, so nothing to configure.

---

## 4. Updating the site later

Push to `main` and Cloudflare rebuilds automatically. Every push also gets its own preview URL,
which is a convenient way to send a proposed change to compliance without touching production.

If you'd rather deploy without Git, `wrangler.jsonc` is included:

```bash
npx wrangler deploy
```

---

## 5. Before you point the domain — the real checklist

| | Item | Why it matters |
|---|---|---|
| ☐ | **LPL compliance review** | The footer disclosure and `disclosures.html` still carry `[PENDING LPL COMPLIANCE REVIEW]` markers, and the registered-states sentence is a placeholder. This is the blocking item. |
| ☐ | **Second Formspree form** | `schedule.html` still posts to form ID `mdarrkly` — the *same* form as overwatch-wealth.com. Create a second form at formspree.io and swap the ID in the `action` attribute, or meeting requests from both sites land in one undifferentiated inbox. The hidden `_subject` field already says `winslowskelton.com`, so you'd be able to tell them apart in the email body, but separate forms are cleaner. |
| ☐ | **Headshots** | `about.html` uses initials in `.avatar` divs. Replace with `<img>` tags when photos are ready. |
| ☐ | **Insights backlog** | Four of the five cards on `blog.html` are placeholders pointing at the post template. Either publish real posts or trim the grid before launch. |
| ☐ | **LPL tracking numbers** | The Midyear Outlook post has an `[Insert LPL tracking number per compliance review.]` marker. |

If you do attach the domain before approval, either add `Disallow: /` to `robots.txt` temporarily
or keep the site behind Cloudflare Access — an indexed, unapproved advisor site is the kind of
thing compliance asks about later.

---

## 6. What's shared with the Overwatch site, and what isn't

**Shared:** page structure, component classes, copy skeleton, the Formspree account, the client
portal links (eMoney/AccountView/Wealth.com), and the team's contact details.

**Not shared:** brand tokens, fonts, logo, favicon, OG card, page titles and meta descriptions, and
the hero/CTA copy that carried the Overwatch "watching over you" metaphor.

A change to shared structure has to be made in both repos. If that becomes a chore, the natural next
step is to pull the header/footer into a small template and generate both sites from one source —
but at two sites and nine pages, copying the change is still cheaper than building that.
