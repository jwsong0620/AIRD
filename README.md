# AIRD Lab Website

AI for Reliability & Diagnosis Lab. (AIRD), Dongguk University — static site for GitHub Pages.

## Files

- `index.html` … Home
- `notice.html`, `people-*.html`, `research-*.html`, `pub-*.html`, `contact.html`
- `assets/style.css` … design
- `assets/img/` … photos

## Publish on GitHub Pages

1. Create a new public repository (e.g. `aird-lab`).
2. Upload every file in this folder (keep the `assets` folder).
3. Repository → Settings → Pages → Source: "Deploy from a branch", Branch: `main` / `(root)` → Save.
4. After about 1 minute the site is live at `https://<username>.github.io/aird-lab/`.

## Connect the school domain (e.g. aird.dgu.ac.kr)

1. Ask the school IT team to add a DNS record:
   `CNAME  aird  →  <username>.github.io`
2. Repository → Settings → Pages → Custom domain: `aird.dgu.ac.kr` → Save
   (this creates a `CNAME` file in the repository).
3. When the DNS check passes, tick "Enforce HTTPS".
