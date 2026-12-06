# yandere.me — GitHub Pages

This is the finished site, ready to publish. No building, no installs, no Lovable badge.

## Publish it (about 3 minutes)

1. Go to **github.com** and create a **new repository**. Make it **Public**, name it whatever
   you like (for example `yandere`), and leave it empty — don't tick "Add a README file".
2. On the new repository page click **Add file → Upload files**.
3. Drag **the contents of this folder** onto the upload page: `index.html`, the `assets`
   folder, `favicon.png`, `robots.txt`, `CNAME`, `.nojekyll`.
   (Drag the files themselves, not a zip.)
4. Click **Commit changes**.
5. Open **Settings → Pages**. Under *Build and deployment* set:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / **/ (root)**
   Click **Save**.
6. Wait about a minute. Your site is live at
   `https://<your-github-username>.github.io/<repository-name>/`

## Your own domain (yandere.me)

The `CNAME` file already tells GitHub Pages to serve **yandere.me**.

1. In **Settings → Pages**, the *Custom domain* box should already show `yandere.me` —
   click **Save**.
2. At the company where you bought yandere.me, point the DNS at GitHub:
   - **A records** for the root domain (`yandere.me`):
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - **CNAME record** for `www`: `<your-github-username>.github.io`
3. Back in **Settings → Pages**, tick **Enforce HTTPS** once the domain is live.

Prefer the free `github.io` address instead? Delete the `CNAME` file.

## Updating the site later

Come back to Lovable, ask for the change, then ask for a fresh export and replace the
files in the repository (upload the new ones over the old, commit). Pages redeploys on
its own.

## Files in here

- `index.html` — the page
- `assets/` — the code and styles the page loads
- `favicon.png` — the browser tab icon
- `robots.txt` — tells search engines they may read the site
- `CNAME` — the custom domain
- `.nojekyll` — tells GitHub Pages to serve the files exactly as they are
