# Complete Guide to Actions in Bing Webmaster Tools (BWT)

This guide summarizes the key settings and tools in Bing Webmaster Tools for indexing your projects on Bing, DuckDuckGo, Yahoo, and AI-powered answer engines (such as ChatGPT Search and Microsoft Copilot).

---

## Phase 1: Initial Setup (One-time process)

1. **Import sites from Google Search Console**
* **Where:** Top-left dropdown menu > `+ Add a site` > Blue **Import** button (left-hand column). 
* **Action:** Connect the Google account where your domains are verified. Bing will automatically import properties and sitemaps without requiring additional DNS records. 
* **Note:** Only add projects that are already live in production.

2. **Verify or submit your Sitemap**
* **Where:** Left-hand menu > `Sitemaps`. 
* **Action:** Confirm that your sitemap URL (e.g., `sitemap-index.xml` or `sitemap.xml`) appears with a *Success* status. If it is missing, add it manually using **Submit sitemap**.

3. **Real-time indexing (IndexNow)**
* **Automated method (Recommended):** Enable **Crawler Hints** in Cloudflare (`Caching > Configuration`). This eliminates the need to upload API key `.txt` files to your repositories. 
* **Manual method (For urgent cases):** Left-hand menu > `URL Submission` > **Submit URLs** to trigger an immediate crawl of specific, newly published links.

---

## Phase 2: Technical SEO Audit (Ongoing maintenance)

1. **Run a full site audit (Site Scan)**
* **Where:** Left-hand menu > `Site Scan` > **Start new scan**. 
* **Action:** Analyze your entire website or sitemap to identify technical issues. * **What to fix:** Prioritize **errors marked in red** (broken `404` links, duplicate `<title>` tags, missing `<meta description>` tags, or absent `<h1>` headings).

2. **Review URL blocking or management**
* **Where:** Left-hand menu > `Blocked URLs` (or the *Security and Privacy* section). 
* **Action:** Temporarily hide specific test paths or deleted pages from Bing search results.

---

## Phase 3: Content and Performance Research (Growth)

1. **Discover keywords and blog topics**
* **Where:** Left-hand menu > `Keyword Research`. 
* **Action:** Search for core terms relevant to the project, filtering by country/language. 
* **How ​​to leverage this:**
* Review **Related keywords** to optimize subheadings (`<h2>`, `<h3>`) and landing page descriptions. 
* Review **Question-based keywords** to generate specific ideas for blog posts (`blog.tomanote.app`). 
* Analyze the table at the bottom (**Top 10 URL Rankings**) to see how top-performing competitors craft their titles.

2. **Monitor organic traffic and AI mentions**
* **Where:** `Search Performance` and `AI Performance (BETA)`. 
* **Action:** Check which search queries are generating impressions/clicks, and identify which pages are being cited in AI-generated responses (such as those from Copilot).
