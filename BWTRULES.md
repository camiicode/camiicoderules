---

## 1. Google Search Console Verification
* **Path in Google Search Console:** Add property > Domain.
* **Automatic:** Select `Cloudflare.com` as the provider > **Start verification** > Authorize via the pop-up window.
* **Manual (if automatic verification fails):**
1. Change the provider to *Any DNS provider* and copy the `TXT` record (`google-site-verification=...`). 
2. Go to Cloudflare > **DNS > Records > Add record**. 
3. Configure: Type `TXT`, Name `@`, Content `[copied code]`. 
4. Save, then return to Search Console to verify.
