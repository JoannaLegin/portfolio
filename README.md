# joannalegin.com – portfolio (GitHub Pages)

Plain HTML/CSS/JS – no build step, no server, no monthly fees.

## 1. Upload to GitHub
1. Create a free account on github.com (e.g. `joannalegin`).
2. New repository → name it e.g. `portfolio` → **Public** → Create.
3. **Add file → Upload files** → drag in **everything from this folder** (`index.html`, the `img` folder, `CNAME`, `.nojekyll`, this README) → **Commit changes**.
   Hidden files (`.nojekyll`): if your computer hides them, the site still works without it.

## 2. Turn on GitHub Pages
Repository → **Settings → Pages** → Source: **Deploy from a branch** → Branch `main`, folder `/ (root)` → **Save**.
After 1–2 minutes the site is live at `https://<your-username>.github.io/portfolio/`.

## 3. Connect joannalegin.com (home.pl)
In **Settings → Pages → Custom domain** type `joannalegin.com` → Save.

In the home.pl panel → Domains → joannalegin.com → DNS:
- If the name servers are Wix (`ns…wixdns.net`), first switch back to the default home.pl name servers.
- Delete the old A / CNAME records pointing to Wix and add:

| Type  | Host  | Value                   |
|-------|-------|-------------------------|
| A     | @     | 185.199.108.153         |
| A     | @     | 185.199.109.153         |
| A     | @     | 185.199.110.153         |
| A     | @     | 185.199.111.153         |
| CNAME | www   | `<your-username>.github.io` |

- Do **not** touch the MX records (email).

Wait a few hours, then tick **Enforce HTTPS** in Settings → Pages.
Cancel the Wix plan only once the new site works at joannalegin.com.

## 4. Updating later
- Texts: edit `index.html` directly on GitHub (pencil icon) → Commit.
- New project: upload the image to `img/` and add one line to the `P` list in the script near the bottom of `index.html`, e.g.
  `['p30.jpg','Brand name','What it is'],`
- Contact: the e-mail address is in the "Summit" section of `index.html` (search for `contact@joannalegin.com`).
