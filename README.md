# omeliohopwood.com

My personal site: plain HTML and CSS, hosted free on GitHub Pages. No build
step, no framework.

## Before going live: fill in the placeholders

Find and replace these in `index.html`:

| Placeholder | Replace with |
|---|---|
| `Ohopwood` | your GitHub username |
| `YOUR-CODEBERG-USERNAME` | your Codeberg username |
| `YOUR-LINKEDIN` | the end of your LinkedIn profile URL |

Optional: add an email button in the Contact section.

```bash
grep -n "YOUR-" index.html   # should print nothing when you're done
```

## Deploy to GitHub Pages

Your current site (the old capstone page) is probably already a GitHub
Pages repo. If so, replace its contents with these files. If not:

1. Create a public repo, e.g. `omeliohopwood.com`, and push these files to
   the `main` branch.
2. Repo **Settings → Pages**: Source = *Deploy from a branch*, Branch =
   `main`, folder `/ (root)`. Save.
3. Still in Pages settings, set **Custom domain** to `www.omeliohopwood.com`
   (the `CNAME` file already says this).
4. At your domain registrar, set the DNS records:
   - `www` → **CNAME** → `Ohopwood.github.io`
   - apex `@` → **A** records → `185.199.108.153`, `185.199.109.153`,
     `185.199.110.153`, `185.199.111.153`
5. Once GitHub shows the DNS check as passing, tick **Enforce HTTPS**.

DNS changes can take a while to spread. `.nojekyll` tells GitHub Pages to
serve the files as they are, without running Jekyll.

## Updating the site

Edit `index.html`, then:

```bash
git add -A && git commit -m "Update projects" && git push
```

GitHub redeploys in about a minute.

## Preview locally

With DDEV (config in `.ddev/`, no database container):

```bash
ddev start
ddev launch        # opens https://omeliohopwood.ddev.site
```

Edits to `index.html` or `styles.css` show up on refresh. `ddev stop` when
you're done.

Without DDEV:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Later

- Move projects into Markdown files and generate the page with a small
  Python script (Jinja2 + markdown) — a good Python learning project.
- Add a Writing section once the first blog post exists.
