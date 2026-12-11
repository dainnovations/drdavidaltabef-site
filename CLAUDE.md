# drdavidaltabef.com

Static HTML/CSS site with no build step. GitHub Pages deploys it from `main` / (root) of github.com/dainnovations/drdavidaltabef-site (public). The live site updates about a minute after each push to `main`.

This folder (`~/Sites/drdavidaltabef-site`) is the working copy. Edit the HTML and CSS here directly.

## Hosting and DNS

- Cloudflare is the domain registrar and runs DNS.
- The A records (185.199.108–111.153) and the www CNAME (dainnovations.github.io) must stay DNS-only (grey cloud). Proxying them breaks the GitHub Pages certificate.
- www redirects to the apex domain.
- Email runs on Google Workspace. Never touch the MX, SPF, DKIM or DMARC records.

## Pages

- Real pages: index, about, coaching, therapy, workshops, contact, product-advisory, listening, listening-registered, 404.
- `listening.html` has its own self-contained styles and does not load `styles.css`.
- `listening-registered.html` is noindex.
- `404.html` is styled and retries the lowercase / no-`.html` form of the path.
- `home.html`, `blog.html`, `about-david.html` and `consulting.html` are meta-refresh stubs for old Squarespace URLs.

## Conventions

- Clean URLs everywhere. Link internally as `/about`, never `about.html`.
- Every page needs a canonical and an og:url in clean form (`https://drdavidaltabef.com/about`) and an entry in `sitemap.xml`.
- Never rename a live page. If an old URL needs to keep working, add a meta-refresh stub at that path.
- `styles.css` still uses the old variable names (`--cream`, `--blue`, `--ink` and so on) with the "Coastal Fog" theme's values. Keep the names, because inline styles in the pages reference them.
- JSON-LD structured data is on index, about, therapy and coaching. The address is city-only (Amherst, MA): no street, no zip.
- Every real page (not the stubs) carries the favicon links and the Cloudflare Web Analytics beacon just before `</body>`.
- Forms post to Formspree (`https://formspree.io/f/mkoddrdn`) and include a `_gotcha` honeypot. Therapy inquiries go to Psychology Today instead.
- Use David's copy verbatim. Don't rewrite or soften the wording unless David asks.

## Old Dropbox copy

An older copy lives at `Dropbox/Claude Cowork/Career Advisor/Online Presence/Website/Website Aug 2026/drdavidaltabef-site`. It is an archive only. It holds a stale `build.py`: never run it, because it would overwrite the current pages.

## Before pushing

- Check for broken internal links.
- Make sure the canonicals, og:urls and `sitemap.xml` agree.
- Ask David before every push to `main`, since it publishes the site.
