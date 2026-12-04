# yifanwang.net

Personal website, plain HTML/CSS, hosted on GitHub Pages.

| File | Page |
|---|---|
| `index.html` | Home (`/`) |
| `research.html` | Redirects old `/research` links to `/#research` |
| `new-page.html` | Other (`/new-page`, kept so old links still work) |
| `assets/style.css` | All styling (colours/fonts at the top) |
| `assets/img/` | Images |
| `s/` | PDFs (same `/s/...` paths as the old Squarespace site) |
| `CNAME` | Tells GitHub Pages to serve this repo at `www.yifanwang.net` |

## Editing

Edit the HTML, then commit and push — GitHub Pages republishes in about a minute:

```bash
git add -A
git commit -m "Update website"
git push
```

To add a paper, copy one `<article class="paper">…</article>` block in `index.html`.

Preview locally: `python -m http.server 8000` in this folder, then open http://localhost:8000
(locally use `research.html`; on GitHub Pages `/research` works without `.html`).

---

## One-time setup: publish on GitHub

1. Create a **public** repository on GitHub, e.g. `yifan-website` (no README/license — this folder already has files).
2. In this folder:
   ```bash
   git remote add origin https://github.com/<your-username>/yifan-website.git
   git push -u origin main
   ```
3. On GitHub: **Settings → Pages** → *Source: Deploy from a branch* → Branch `main`, folder `/ (root)` → Save.
4. After a minute the site is live at `https://<your-username>.github.io/yifan-website/`
   (styling may look broken at that URL because links start with `/` — it will be correct once the custom domain is active).
5. Still in **Settings → Pages**, *Custom domain* should already show `www.yifanwang.net` (from the `CNAME` file).

## Point the domain at GitHub

You don't have to transfer the domain away from Squarespace — you only need to change its DNS records
(Squarespace → **Domains → yifanwang.net → DNS settings**). If you do transfer it to another registrar, set the same records there.

1. Delete the existing Squarespace records (the `A` records for `@` and the `CNAME` for `www` pointing to `ext-cust.squarespace.com` / Squarespace IPs).
2. Add:

   | Type | Host | Value |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | `<your-username>.github.io` |

   (Optional IPv6 `AAAA` for `@`: 2606:50c0:8000::153, 2606:50c0:8001::153, 2606:50c0:8002::153, 2606:50c0:8003::153)
3. Wait for DNS to update (minutes to a few hours). GitHub's Pages settings will show "DNS check successful".
4. Tick **Enforce HTTPS** in Settings → Pages once it becomes available.
5. Recommended: verify the domain in GitHub (**your profile Settings → Pages → Add a domain**) so nobody else can claim it.

Only cancel the Squarespace website plan **after** the new site works at https://www.yifanwang.net
— and if the domain itself is registered through Squarespace, keep the domain registration (or transfer it) so it doesn't expire.
