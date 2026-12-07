# GH-300 Mock Exam – how to publish this site

A free, static website: no server, no database, no build step. Everything runs in the visitor's browser.

## What's in the folder

| File | What it does |
|---|---|
| `index.html` | The whole site: mock exam, practice mode, study material, FAQ, all SEO tags |
| `og-image.png` | Preview picture shown when the link is shared on WhatsApp, LinkedIn, X |
| `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `icon-192.png`, `icon-512.png` | Browser-tab and phone icons |
| `site.webmanifest` | Lets people "Add to Home screen" on phones |
| `robots.txt` | Tells Google it may crawl the site and where the sitemap is |
| `sitemap.xml` | List of pages for search engines |
| `404.html` | Friendly "page not found" page |
| `.nojekyll` | Tells GitHub Pages to serve files as they are |

---

## Step 1 – Put in your real web address (2 minutes)

The files contain the placeholder **`https://deepa-sudo.github.io/gh300-mock-exam/`**.

- Using GitHub Pages with a repo called `gh300-mock-exam`? Just replace `deepa-sudo` with your GitHub username.
- Using Netlify, Vercel or your own domain? Replace the whole placeholder with your real address (keep the `/` at the end).

Replace it in **3 files**: `index.html` (about 10 places), `robots.txt`, `sitemap.xml`.
In VS Code: **Ctrl+Shift+H** (Find & Replace in files) → paste the placeholder → type your URL → **Replace All**.

---

## Step 2 – Publish (pick ONE option)

### Option A: GitHub Pages (free, recommended)

1. Sign in at github.com → click **+** (top right) → **New repository**.
2. Name it `gh300-mock-exam`, set it to **Public**, click **Create repository**.
3. On the new repo page click **uploading an existing file**, drag in **all files from this folder** (including `.nojekyll`; on Windows/Mac turn on "show hidden files" to see it), then click **Commit changes**.
   - Or from a terminal inside this folder:
     ```bash
     git init
     git add .
     git commit -m "GH-300 mock exam site"
     git branch -M main
     git remote add origin https://github.com/deepa-sudo/gh300-mock-exam.git
     git push -u origin main
     ```
4. In the repo go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/ (root)** → **Save**.
5. Wait 1–2 minutes. Your site is live at `https://deepa-sudo.github.io/gh300-mock-exam/`.

To update later: edit the file on GitHub (pencil icon) or push again. The site refreshes in about a minute.

### Option B: Netlify Drop (no account setup, 1 minute)

1. Open https://app.netlify.com/drop
2. Drag this whole folder onto the page. You get a live link immediately.
3. Sign up (free) to keep it, then **Site configuration → Change site name** to something like `gh300-mock-exam` → your URL becomes `https://gh300-mock-exam.netlify.app/`.
4. Put that URL into Step 1 and drag the folder again to redeploy.

### Option C: Vercel

1. Push the folder to a GitHub repo (Option A steps 1–3).
2. Go to https://vercel.com/new → import that repo → **Framework preset: Other** → **Deploy**.

### Optional: your own domain (e.g. `gh300prep.in`)

Buy a domain (GoDaddy, Namecheap, Hostinger, etc.).
- GitHub Pages: **Settings → Pages → Custom domain** → enter it, then at your domain provider add the DNS records GitHub shows you. Tick **Enforce HTTPS**.
- Netlify/Vercel: **Domains → Add domain** and follow the DNS instructions.
Then redo Step 1 with the new domain.

---

## Step 3 – Get found on Google (SEO after launch)

1. **Google Search Console** – https://search.google.com/search-console
   - Add property → **URL prefix** → paste your site URL.
   - Verify with the **HTML tag** method: copy the `<meta name="google-site-verification" ...>` tag, paste it in `index.html` where the comment says *"Paste your Google Search Console / Bing verification tags here"*, re-upload, click **Verify**.
   - Left menu **Sitemaps** → enter `sitemap.xml` → **Submit**.
   - **URL Inspection** → paste your home URL → **Request indexing**.
2. **Bing Webmaster Tools** – https://www.bing.com/webmasters → "Import from Google Search Console" (one click). This also covers DuckDuckGo and Yahoo.
3. **Test your tags**
   - Rich results (FAQ / structured data): https://search.google.com/test/rich-results
   - Social preview: https://www.opengraph.xyz or LinkedIn Post Inspector https://www.linkedin.com/post-inspector/
   - Speed & SEO score: https://pagespeed.web.dev
4. **Get your first visitors / backlinks** – share the link on LinkedIn, in r/GithubCopilot, dev.to, Hashnode, Microsoft Tech Community, and in your study groups. Links from other sites are the biggest ranking factor after content.
5. When you add or change questions, update `<lastmod>` in `sitemap.xml` to the new date.

Indexing usually takes a few days to two weeks for a new site.

## SEO already built in

- Title (under 70 chars of keywords up front), meta description, keywords, canonical URL, robots and googlebot tags
- Open Graph + Twitter/X card tags with a 1200×630 preview image
- JSON-LD structured data: `WebSite`, `LearningResource` (aligned to the GH-300 certification) and `FAQPage`
- One `<h1>`, clear `<h2>`/`<h3>` headings, semantic `<header>/<main>/<footer>/<nav>`, skip link, descriptive link text
- `robots.txt`, `sitemap.xml`, web manifest, favicons, `theme-color`, mobile-friendly responsive layout, light/dark mode
- Fast: single file, no frameworks, fonts preconnected

## Before you go public

- The footer says the site is independent and not affiliated with GitHub/Microsoft – keep it.
- Only publish questions you have the right to share. Microsoft's exam rules forbid sharing real exam questions ("brain dumps"), and question banks copied from paid courses or PDFs may be someone else's copyright. If you're unsure where the questions in your PDF came from, rewrite them in your own words first.
