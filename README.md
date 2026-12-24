# ToolSuite — Ready-to-Deploy Static Micro-Tools Website

This folder contains your complete, zero-cost, AdSense-ready static website with 4 tools and all trust/policy pages:

- `index.html` — ToolSuite Hub Homepage (searchable, filterable)
- `image-compressor.html` — QuickKB Exact-Size Image Compressor & Resizer
- `emi-sip-calculator.html` — FinCalc EMI, Loan & SIP Calculator
- `cgpa-calculator.html` — GradePulse All-India CGPA & SGPA Calculator (35+ universities)
- `resume-builder.html` — SnapResume 10-Design ATS Resume & Biodata Builder
- `about.html`, `contact.html`, `privacy-policy.html`, `terms.html` — Required trust & policy pages for AdSense
- `robots.txt` & `sitemap.xml` — Search engine discovery files

## Option 1: Deploy Free on Cloudflare Pages (Fastest — 30 Seconds)

1. Go to https://dash.cloudflare.com/ and sign in (free account).
2. Click **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
3. Give your project a name (e.g., `toolsuite`) and drag-and-drop this unzipped folder.
4. Click **Deploy site** — your live `https://toolsuite.pages.dev` URL is ready immediately.

## Option 2: Deploy Free on GitHub Pages

1. Create a new public repository on https://github.com (e.g., `toolsuite`).
2. Click **Add file** → **Upload files**, drag all files from this folder, and click **Commit changes**.
3. Go to **Settings** → **Pages**, set **Branch** to `main` and folder to `/ (root)`, and click **Save**.
4. Your site goes live in ~1 minute at `https://<your-username>.github.io/toolsuite/`.

## Before Applying for Google AdSense (Quick Checklist)

1. **Update your site URL:** Open `sitemap.xml` and `robots.txt`, replace `https://YOUR-SITE-URL` with your live Cloudflare Pages, GitHub Pages, or custom domain URL, and submit `sitemap.xml` in Google Search Console.
2. **Paste AdSense code after approval:**
   - Search for `ADSENSE_HEAD_SCRIPT` in the HTML files to paste your AdSense Auto Ads `<script>` in `<head>`.
   - Optionally uncomment `ADSENSE_SLOT_HOME` in `index.html` or `ADSENSE_SLOT_TOOL` in the 4 tool pages and replace `ca-pub-XXXXXXXXXXXXXXXX` / `XXXXXXXXXX` with your real publisher and slot IDs.
   - Add an `ads.txt` file to this root folder with the line Google AdSense provides.
