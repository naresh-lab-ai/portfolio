# Naresh Vesamsetti — Portfolio

A single-page personal portfolio built as static HTML/CSS (no build step, no dependencies).
Everything lives in `index.html`, with the résumé PDF alongside it.

## Files

- `index.html` — the whole site (styles + the hero topology animation are inline)
- `Naresh_Vesamsetti_Resume.pdf` — linked by the "Download résumé" button
- `.nojekyll` — tells GitHub Pages to serve files as-is

## Deploy to GitHub Pages (project repo → `username.github.io/portfolio`)

1. Create a new repository on GitHub, e.g. `portfolio`.
2. Upload these files to the repo root (drag-and-drop in the GitHub UI, or push with git):

   ```bash
   git init
   git add .
   git commit -m "Add portfolio site"
   git branch -M main
   git remote add origin https://github.com/<your-username>/portfolio.git
   git push -u origin main
   ```

3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**,
   pick branch **main** and folder **/ (root)**, then **Save**.
5. Wait ~1 minute. Your site goes live at:

   ```
   https://<your-username>.github.io/portfolio/
   ```

### Want it at the root (`username.github.io`) instead?

Name the repository exactly `<your-username>.github.io` and push the same files.
The site then serves from `https://<your-username>.github.io/`. No code changes needed —
all links in the site are relative, so it works either way.

## Updating your résumé

Replace `Naresh_Vesamsetti_Resume.pdf` with a new file of the same name and push again.
The download button will pick it up automatically.

## Custom domain (optional)

Add a file named `CNAME` containing your domain (e.g. `naresh.dev`), then configure the
DNS records your registrar needs per GitHub's custom-domain guide.
