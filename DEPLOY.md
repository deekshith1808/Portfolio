# Deploying Your Portfolio & Setting Up a Custom Domain

Your portfolio is a fast, zero-build static site (`index.html` + `assets/certs/` + `404.html` + `robots.txt` + `sitemap.xml`). You can host it online for **free** with automatic HTTPS.

---

## Option 1: GitHub Pages (Free `deekshith1808.github.io` Domain — Fastest)

1. Go to GitHub and create a new **public** repository named exactly:
   `deekshith1808.github.io`
2. In your terminal inside `/Users/deekshithmd/Portfolio`, run:
   ```bash
   git init
   git add .
   git commit -m "Initial professional portfolio"
   git branch -M main
   git remote add origin https://github.com/deekshith1808/deekshith1808.github.io.git
   git push -u origin main
   ```
3. On GitHub, open **Settings → Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)`
   - Click **Save** and enable **Enforce HTTPS**.
4. Your site will be live within 1–2 minutes at:
   `https://deekshith1808.github.io/`

---

## Option 2: Cloudflare Pages / Vercel / Netlify (Free)

- **Vercel:** Push to any GitHub repo → import at [vercel.com/new](https://vercel.com/new) → click **Deploy** (no build command needed).
- **Netlify:** Drag and drop the `Portfolio` folder at [app.netlify.com/drop](https://app.netlify.com/drop) for an instant URL, or connect your GitHub repo.
- **Cloudflare Pages:** Connect your GitHub repo at [dash.cloudflare.com](https://dash.cloudflare.com) → **Workers & Pages → Create → Pages**.

---

## Connecting a Custom Domain (e.g., `deekshithmd.dev` or `deekshithmd.me`)

### Recommended Domain Ideas
- `deekshithmd.dev` (great for developers — includes mandatory HTTPS)
- `deekshithmd.me` (often free for 1 year with the [GitHub Student Developer Pack](https://education.github.com/pack) via Namecheap!)
- `deekshith.dev`
- `deekshithmd.com`

### DNS Setup (if using GitHub Pages)
1. Register your domain (e.g., Namecheap via GitHub Student Pack, Cloudflare Registrar, or Porkbun).
2. Add a `CNAME` file in this folder containing only your domain name (for example: `deekshithmd.dev`).
3. In your domain registrar's DNS settings, add:
   - **4 `A` records** for `@` (apex domain):
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - **1 `CNAME` record** for `www` pointing to:
     - `deekshith1808.github.io`
4. In GitHub **Settings → Pages → Custom domain**, enter your domain and click **Save**, then check **Enforce HTTPS**.
5. Finally, update `https://deekshith1808.github.io/` in `index.html`, `robots.txt`, and `sitemap.xml` to your new domain.
