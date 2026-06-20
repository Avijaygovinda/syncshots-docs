# SyncShots — public docs

Privacy Policy, Terms, Support, and How-to pages for the SyncShots app,
hosted free on GitHub Pages. This is a **separate public repo** so the app's
source stays private.

## Publish (one time)

1. Create a new **public** repo on GitHub named **`syncshots-docs`**
   (owner: `Avijaygovinda`).
2. From this folder:
   ```bash
   git init
   git add .
   git commit -m "SyncShots docs"
   git branch -M main
   git remote add origin https://github.com/Avijaygovinda/syncshots-docs.git
   git push -u origin main
   ```
3. GitHub → repo **Settings → Pages** → Source: **Deploy from branch** →
   branch `main`, folder **`/ (root)`** → Save.
4. Wait ~1 min. Live at:
   `https://avijaygovinda.github.io/syncshots-docs/`

## URLs (use in App Store Connect)

- Privacy: `https://avijaygovinda.github.io/syncshots-docs/privacy.html`
- Support: `https://avijaygovinda.github.io/syncshots-docs/support.html`
- Terms:   `https://avijaygovinda.github.io/syncshots-docs/terms.html`
- How-to:  `https://avijaygovinda.github.io/syncshots-docs/how-to.html`

> If you name the repo something else, update `_docsBase` in
> `lib/core/constants/app_constants.dart` of the app to match.
