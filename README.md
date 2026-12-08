# Bhumi Purohit — academic website

Plain HTML/CSS site, ready for GitHub Pages (no build step).

## Publish
1. Create a repo named `<your-github-username>.github.io` on GitHub.
2. From this folder:
   ```
   git init && git add . && git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/<your-github-username>/<your-github-username>.github.io.git
   git push -u origin main
   ```
3. On GitHub: Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
   The site goes live at `https://<your-github-username>.github.io` within a minute or two.

## Edit
- `index.html` — Home / bio
- `books.html` — both book projects
- `research.html` — articles, working papers, work in progress
- `assets/css/style.css` — colors and fonts (`--grey`, `--max` column width)
- The navigation bar is repeated at the top of each page; update every page if you add or remove one.

## Search engines
- `sitemap.xml` lists the pages for Google. If you add or remove a page, update it too.
- Each page has a `<link rel="canonical">` tag naming its official address. If you move to a custom domain, update these, `sitemap.xml` and `robots.txt`.

## Updating your CV
Replace `cv/Purohit_CV.pdf` with the new file (keep the same name), then commit and push. The cv links on every page already point to it.
