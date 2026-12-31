# omeliohopwood.com

My personal site: plain HTML and CSS, hosted on GitHub Pages at `www.omeliohopwood.com`. No build step, no framework.

Focuses on:
- **delistening** — my solo entrepreneurial project for direct-to-fan music and engagement analytics through song structure.
- **Paradox Sandbox** — my self-hosted, privacy-first Swiss cloud research infrastructure and lab for AI, data engineering, and experimental projects (including **WheresHoffa**, private Forgejo repo redundancy for delistening, and **Rating Auditor**).
- **Hobbies & homelab** — Unraid, custom PC builds, Emby, music, and data science.

## Preview locally

With DDEV (config in `.ddev/`, no database container):

```bash
ddev start
ddev launch        # opens https://omeliohopwood.ddev.site
```

Edits to `index.html` or `styles.css` show up on refresh. `ddev stop` when you're done.

Without DDEV:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Updating & deploying

Edit `index.html` or `styles.css`, then commit and push to `main`:

```bash
git add -A && git commit -m "Update site" && git push
```

GitHub Pages serves the root of `main` directly (`.nojekyll` disables Jekyll processing, and `CNAME` maps `www.omeliohopwood.com`).
