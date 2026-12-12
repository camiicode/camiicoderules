# Complete Guide to Actions in Google Search Console (GSC)

This guide summarizes everything you can configure, execute, and monitor within Google Search Console to manage your web projects' presence on Google.

---

## Google Search Console Verification

* **Path in Google Search Console:** Add property > Domain.
* **Automatic:** Select `Cloudflare.com` as the provider > **Start verification** > Authorize via the pop-up window.
* **Manual (if automatic verification fails):**

1. Change the provider to *Any DNS provider* and copy the `TXT` record (`google-site-verification=...`). 
2. Go to Cloudflare > **DNS > Records > Add record**. 
3. Configure: Type `TXT`, Name `@`, Content `[copied code]`. 
4. Save, then return to Search Console to verify.

---

## Phase 1: Initial Setup (One-time process)

1. **Verify Domain Ownership**
* **Where:** Property selector (top left) > `+ Add property` > **Domain** type. 
* **Action:** Validate ownership via a DNS record (`TXT`) through your provider (e.g., Cloudflare). This automatically covers `http`, `https`, `www`, and subdomains.

2. **Submit a Sitemap**
* **Where:** Left-hand menu > `Indexing > Sitemaps`. 
* **Action:** Paste the path to your sitemap (e.g., `sitemap-index.xml` or `sitemap.xml`) and click **Submit**. This provides Google with a complete list of the pages on your website.

3. **Request Manual Indexing for Key Pages**
* **Where:** Top search bar (**Inspect any URL**). 
* **Action:** Paste the URL of your homepage and your main commercial pages one by one, wait for the analysis, and click **Request indexing** to accelerate the initial crawl (limit is approximately 10 requests per day).

---

## Phase 2: Maintenance and Technical Control (On-demand)

1. **Check How Google Sees a Live Page**
* **Where:** Top search bar > Inspect URL > **Test live URL** button (top right). 
* **Action:** Allows you to view a screenshot and the exact HTML code rendered by Googlebot—ideal for confirming that your Astro/React applications are not loading as blank pages. 2. **Validate error fixes**
* **Where:** `Indexing > Pages` (or in *Web Vitals* / *HTTPS* reports). 
* **Action:** If Google reports an error (e.g., a `404` broken link or a block via `robots.txt`), once you have corrected it in your code, go to the error details and click **Validate fix** so that Google can re-examine it.

3. **Temporarily hide or remove URLs**
* **Where:** `Indexing > Removals > New request`. 
* **Action:** Prevent a URL from appearing in search results for 6 months (useful if you accidentally published a test path or deleted a page).

---

## Phase 3: SEO Analysis and Optimization (Weekly/Monthly Review)

1. **Analyze keywords and organic traffic**
* **Where:** `Performance > Search results`. 
* **Action:** Enable the metrics for *Clicks, Impressions, Average CTR*, and *Average position*. Check the **Queries** tab to discover the exact terms users are searching for, and incorporate those phrases into your titles and text.

2. **Audit indexing status**
* **Where:** `Indexing > Pages`. 
* **Action:** Review the *Why pages aren't indexed* section. If you see important paths marked as **"Crawled - currently not indexed,"** it means they require more valuable content or need to be better differentiated from other pages.

3. **Monitor speed and user experience**
* **Where:** `Experience > Core Web Vitals` and `HTTPS`. 
* **Action:** Confirm that your URLs have a **Good** (green) status on both mobile and desktop devices. 4. **Review internal and external links**
* **Where:** Left-hand menu (at the bottom) > `Links`. 
* **Action:** Check which external websites link to your projects and identify which of your internal pages hold the most authority.

---

## Phase 4: Account Management (`Settings`)

1. **Manage access for team members or clients**
* **Where:** `Settings > Users and permissions`. 
* **Action:** Add the email addresses of partners, developers, or clients, assigning them *Owner*, *Full*, or *Restricted* (read-only) permissions.

2. **Notify of a domain migration**
* **Where:** `Settings > Change of address`. 
* **Action:** Inform Google if you decide to migrate an entire project to a new domain, in order to transfer its search rankings.

3. **Remove old properties**
* **Where:** `Settings > Remove property`. 
* **Action:** Clean up your list by removing abandoned projects or domains you no longer manage.
