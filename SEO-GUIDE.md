# Complete SEO & Backlink Strategy Guide for Plus AI (`www.theplusai.com`)

This guide documents everything already implemented inside the website codebase **and** the exact off-page SEO / backlink-building actions you should take after deploying to `https://www.theplusai.com` so Google, Bing, and AI answer engines (ChatGPT, Perplexity, Google AI Overviews) rank and cite your site.

> **Important note about backlinks:** Real SEO backlinks come from **other trusted websites linking to `https://www.theplusai.com/`**. Putting repeated links inside your own HTML code does not create external backlinks (and spammy link farms hurt rankings). Inside the website, we built clean **internal linking** (nav, contextual section links, Privacy/Terms pages, 404 recovery links, 4-column SEO footer, sitemap). Below is your step-by-step plan to earn **real, high-authority external backlinks**.

---

## 1. What Is Already Implemented in the Codebase

| Area | Implemented Files / Features |
|---|---|
| **On-Page Meta SEO** | Optimized `<title>`, `<meta name="description">`, `keywords`, `robots` (`max-image-preview:large, max-snippet:-1, max-video-preview:-1`), `lang="en-IN"`, geo tags for Bengaluru, India |
| **Canonical & Hreflang** | `<link rel="canonical" href="https://www.theplusai.com/">`, `hreflang="en-in"` & `x-default` |
| **Open Graph & Social Preview** | Custom green-brand `images/og-plus-ai.jpg` (1200×630) + `images/og-plus-ai-square.jpg` (600×600) replacing the outdated purple banner, plus complete OG & Twitter/X Card tags |
| **Favicons & PWA Manifest** | Scalable `images/icons/favicon.svg`, `favicon.ico`, 16×16/32×32 PNGs, `apple-touch-icon.png` (180×180), `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, and `site.webmanifest` |
| **Structured Data (JSON-LD)** | Full `@graph` schema: `Organization`, `LocalBusiness`, `WebSite`, `WebPage`, `BreadcrumbList`, `Service`, `HowTo` (4 steps), `FAQPage` (5 FAQs), `ItemList` (20 tasks), and 4 `VideoObject` entries |
| **Technical Crawl Files** | `robots.txt` (including Googlebot, Bingbot, Image/Video bots & AI search crawlers), `sitemap.xml` (with Image & Video extensions), `llms.txt` (AI search summary) |
| **Server Configs** | `.htaccess` (Apache: HTTPS + `www` 301 redirect, `/index.html` canonicalization, compression, caching, security headers, 404) & `_headers` (Netlify/Cloudflare Pages headers & cache rules) |
| **Performance (Core Web Vitals)** | Hero cutout converted to WebP (`hero_woman_cutout.webp`: **1,057 KB → 115 KB**, ~89% smaller!) with `<picture>` fallback + `<link rel="preload" fetchpriority="high">` |
| **Video SEO** | Fresh poster thumbnails extracted from all 4 real MP4 sample videos into `images/posters/` with explicit `width`/`height` to avoid CLS |
| **Internal Linking & Trust (E-E-A-T)** | Contextual links across About/Tasks/FAQ, 4-column semantic SEO footer with NAP address consistency, new `privacy-policy.html`, `terms.html`, and custom `404.html` |
| **Heading Hierarchy & A11y** | Skip-to-content link, `<main id="main-content">`, task cards upgraded `<h4>` → `<h3>`, CTA banner upgraded `<h3>` → `<h2>` |

---

## 2. Immediate Post-Deploy Checklist (Day 1)

1. **Deploy all new files** including `robots.txt`, `sitemap.xml`, `site.webmanifest`, `llms.txt`, `privacy-policy.html`, `terms.html`, `404.html`, `favicon.ico`, `.htaccess`, `_headers`, `images/og-plus-ai.jpg`, `images/hero_woman_cutout.webp`, `images/icons/`, and `images/posters/`.
2. **Test HTTPS & Canonical Redirects:**
   - Visit `http://theplusai.com`, `https://theplusai.com`, and `https://www.theplusai.com/index.html` — confirm all 301-redirect cleanly to `https://www.theplusai.com/`.
3. **Google Search Console (GSC):**
   - Add Domain property `theplusai.com` (verify via DNS TXT record).
   - Submit sitemap: `https://www.theplusai.com/sitemap.xml`.
   - Use **URL Inspection → Request Indexing** for `/`, `/privacy-policy.html`, and `/terms.html`.
4. **Bing Webmaster Tools:**
   - Import directly from Google Search Console (takes 2 minutes) — powers Bing, DuckDuckGo, Yahoo, and ChatGPT Search discovery.
5. **Validate Rich Results & Social Previews:**
   - [Google Rich Results Test](https://search.google.com/test/rich-results) → verify `FAQPage`, `VideoObject`, `LocalBusiness`, `Organization`, `BreadcrumbList`.
   - [Schema.org Validator](https://validator.schema.org/) → verify zero syntax errors.
   - [Facebook Sharing Debugger](https://developers.facebook.com/tools/debug/) & [LinkedIn Post Inspector](https://www.linkedin.com/post-inspector/) → confirm the new green `₹350/Hour` preview appears when sharing links on WhatsApp/LinkedIn.
   - [PageSpeed Insights](https://pagespeed.web.dev/) → check mobile LCP, CLS, INP.

---

## 3. High-Impact External Backlink Plan (Week 1–8)

### Tier 1: Free High-Authority Foundation Backlinks (Do First)
These establish brand trust, NAP consistency (Name, Address, Phone), and Google Knowledge Graph signals:
- **Google Business Profile** — list *Plus AI Operations Center* at `2nd Floor, Obeya Tranquil, No. 1185, 5th Main Road, 7th Sector, HSR Layout, Bengaluru, Karnataka 560102` with website `https://www.theplusai.com`.
- **LinkedIn Company Page** — create official Plus AI page, link `https://www.theplusai.com`, post sample videos and creator opportunities.
- **YouTube Channel** — upload the 4 real sample videos (with full titles/descriptions + link to `https://www.theplusai.com/#sample-videos` in every description).
- **Instagram / X (Twitter) / Facebook Page** — bio link to `https://www.theplusai.com`, consistent green logo & tagline.
- **Crunchbase, Product Hunt, Startup India, Tracxn, AngelList/Wellfound** — list as an Indian AI & Robotics Data startup with website link.
- **Indian Business Directories** — Justdial, IndiaMART, Sulekha (Bengaluru AI/Data Services category) using the **exact same** HSR Layout address.

### Tier 2: Editorial & Community Backlinks (Weeks 2–4)
- **Creator & Side-Hustle Blogs / YouTube Reviewers in India:** Reach out to student/WFH/freelance YouTubers and bloggers who review part-time earning platforms in India. Offer a clear demo account + head mount guide + verified payout proof so they write honest reviews linking to `www.theplusai.com`.
- **Medium / Substack / Hashnode / Dev.to Articles:** Publish original, genuinely useful articles (do NOT spin/duplicate):
  - *"How First-Person (Egocentric) Video Helps Train Humanoid Robots"*
  - *"Smartphone Recording Tips for AI Training Video Tasks in India"*
  - Include natural contextual links back to `https://www.theplusai.com/#how-it-works` and `https://www.theplusai.com/#tasks`.
- **University Robotics / AI Clubs (Bengaluru & IIT/NITs):** Partner with campus robotics clubs for workshops or contributor drives — `.edu` / `.ac.in` links are among the highest-trust SEO backlinks in existence.
- **Reddit & Quora (Value-First):** Answer genuine questions about egocentric robotics datasets or flexible video recording work transparently (no spam!).

### Tier 3: Digital PR & Linkable Assets (Weeks 4–8)
- Create a future dedicated blog/guide section (`/guides/`):
  - `/guides/phone-head-mount-setup.html` (complete setup guide with comparison of affordable Amazon/Flipkart mounts)
  - `/guides/egocentric-video-ai-training.html` (deep explainer AI journalists & researchers love citing)
  - `/guides/video-quality-checklist.html` (lighting, framing, 1080p 30fps checklist)
- Once you have real published social profile URLs, **add them to `sameAs` inside the `Organization` JSON-LD** in `index.html`:
  ```json
  "sameAs": [
    "https://www.linkedin.com/company/YOUR-HANDLE",
    "https://www.instagram.com/YOUR-HANDLE",
    "https://www.youtube.com/@YOUR-HANDLE",
    "https://x.com/YOUR-HANDLE"
  ]
  ```

---

## 4. Target Keywords to Build Content Around

| Intent | Example Keywords |
|---|---|
| **Brand** | `Plus AI`, `theplusai`, `Plus AI Bengaluru`, `Plus AI video recording` |
| **Transactional (Creators)** | `earn 350 per hour recording videos`, `paid video recording jobs India`, `work from home UPI payout video tasks`, `earn money recording household videos India` |
| **Informational / AI Labs** | `egocentric video dataset India`, `first-person video data collection`, `robotics training video data India` |

---

## 5. What NOT To Do (Google Penalty Risks)
- **Do NOT buy bulk backlinks** on Fiverr or spam directories (e.g., "10,000 backlinks for \$5") — Google's SpamBrain ignores or penalizes them.
- **Do NOT stuff hidden keywords** or repeat invisible links in `index.html`.
- **Do NOT create duplicate/doorway pages** with nearly identical text targeting 50 city names.
- **Optional cleanup note:** Consider compressing/removing unused draft PNGs in `images/` (like `hero_section_3x.png`, `hero_exact_*.png`, `hero_woman_3x*.png`) and the outdated purple `assets/images/logo/og-*.jpg` files to keep your deployed site lighter and prevent crawlers or platforms from picking up the wrong logo.
- **Optional future upgrade:** Notice `css/style.css` is 133 KB and `js/main.js` is 82 KB — minifying them before production upload can shave extra milliseconds off mobile load time.
