# Cloudflare SEO, Performance, and Security Configuration Guide

This guide outlines the essential rules and settings to ensure that Google and the internet can correctly crawl, index, and load your web projects, while avoiding duplicate content and caching issues.

---

## 1. Google Search Console Verification
* **Path in Google Search Console:** Add property > Domain.
* **Automatic:** Select `Cloudflare.com` as the provider > **Start verification** > Authorize via the pop-up window.
* **Manual (if automatic verification fails):**
1. Change the provider to *Any DNS provider* and copy the `TXT` record (`google-site-verification=...`). 
2. Go to Cloudflare > **DNS > Records > Add record**. 
3. Configure: Type `TXT`, Name `@`, Content `[copied code]`. 
4. Save, then return to Search Console to verify.

---

## 2. Redirecting `www` to the Root Domain (301)
*Prevents Google from indexing two different versions of the same site (`https://domain.com` and `domain.com`).*
* **DNS Prerequisite:** Ensure there is an `A` or `CNAME` record named `www` with the **orange cloud (Proxy)** enabled.
* **Path:** `Rules > Redirect Rules > Create rule`.
* **Configuration:** Use the **"Redirect WWW to root"** template (set to `301 - Permanent Redirect`, with "preserve query string" enabled) and **Deploy**.
* **Applies to:** Root domains (e.g., `tomanote.app`, `avsegurosreal.com`, `kajja.online`). **Does not apply** to subdomains such as `docs.` or `blog.`. ---

## 3. Enforce Secure Connection (HTTPS)
* **Path:** `SSL/TLS > Edge Certificates`.
* **Action:** Toggle on **Always Use HTTPS**.
* **Applies to:** All projects and subdomains.

---

## 4. URL Normalization
*Cleans up double slashes (`//`) or improperly encoded characters before they reach your server or hosting provider.*
* **Path:** `Rules > Settings > URL Normalization`.
* **Action:** Enable **Normalize incoming URLs** and **Normalize URLs to origin**.
* **Applies to:** All projects (especially useful for static sites or those built with Astro/React).

---

## 5. Removing Junk Parameters (`fbclid`, `utm_`, `gclid`)
*Prevents duplicate URLs when links are shared via social media.*
* **Path:** `Rules > Redirect Rules > Create rule`.
* **Configuration:**
* **Filter:** Custom expression > `URI query string` `contains` `fbclid` (add more using `OR` if desired). 
* **Destination:** Dynamic > `concat("https://", http.host, http.request.uri.path)`
* **Status Code:** `301` | **Uncheck** *Preserve query string*.
* **When NOT to use:** If you use analytics tools (Google Analytics, Umami, Plausible) and need to track which campaign or social network your visitors are coming from. In that case, rely on the `<link rel="canonical">` tag within your HTML code. ---

## 6. Full Cache Rule (Speed ​​and Core Web Vitals)
*Drastically speeds up loading by serving HTML directly from Cloudflare’s servers.*
* **Path:** `Caching > Cache Rules > Create rule`.
* **Configuration:**
* **Match:** All incoming requests. 
* **Cache eligibility:** Select **Eligible for cache**. 
* **TTL (optional):** If *Edge TTL* appears, set it to 1 or 2 hours; if it does not appear, leave the default automatic value and click **Deploy**.
* **Maintenance:** Whenever you push code changes, go to `Caching > Configuration` and click **Purge everything**.
* **Applies to:** Static sites, blogs, documentation, and landing pages. **Avoid or configure with caution** for applications with dynamic private dashboards that rely on server-side session cookies.

---

## 7. Response Headers and Security
* **Path:** `Rules > Configuration > Managed Transforms`.
* **Action (in the *HTTP response headers* section at the bottom):**
* Enable **Remove "X-Powered-By" headers**. 
* Enable **Add security headers**.
* **Applies to:** All projects.

---

## 8. Bots and AI Crawlers
* **Bot Fight Mode (`Security > Configuration > Bots`):** Keep **disabled** during the initial stages to avoid accidentally blocking link previews (on WhatsApp/social media) or SEO auditing tools.
* **AI Crawl Control (`AI Crawl Control` in the main menu):** Keep set to **Allow** so that AI engines (ChatGPT, Perplexity, Claude) can read and recommend your projects.
