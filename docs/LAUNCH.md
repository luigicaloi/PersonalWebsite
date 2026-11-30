# Launch checklist: moving luigicaloi.com off Wix

Order matters. The domain is at Wix until the Porkbun transfer finishes; the site moves to Cloudflare; Wix is cancelled last.

## 1. Domain transfer (done: Porkbun is registrar, expires Nov 29, 2027)
- [x] Wix → Domains → luigicaloi.com: transfer lock off, EPP (authorization) code requested. WHOIS shows status `ok` (unlocked).
- [x] Porkbun: create account → **Domain Transfer** → `luigicaloi.com` + EPP code → pay (~$11, adds 1 year). Keep WHOIS privacy on.
- [x] Approve the transfer if Wix or Porkbun emails a confirmation link (otherwise it completes automatically in up to 5 days).
- [x] ~~**Fallback:**~~ not needed. If `whois luigicaloi.com` hadn't shown Porkbun by **Nov 27**, renew the domain at Wix for 1 year (the year carries over when the transfer finishes). Don't edit the domain's contact info at Wix (that triggers a 60-day transfer lock).

Check progress any time:
```bash
whois luigicaloi.com | grep -iE 'Registrar:|Expiry|Status'
```

## 2. Cloudflare hosting (can be done before the transfer finishes)
Cloudflare now calls Pages "legacy", so the site runs as a static-assets **Worker** (config in `wrangler.jsonc`).
- [x] Create a free Cloudflare account.
- [x] **Compute → Workers & Pages → Create → Connect GitHub** → choose `luigicaloi/PersonalWebsite`.
  - Project name: `luigicaloi`
  - Build command: `npm run build:checked`
  - Deploy command: `npx wrangler deploy`
  - Node version: pinned to 24 by `.node-version` in the repo
- [x] Open https://luigicaloi.luigicaloi.workers.dev, click through all pages, and test the redirects (all checked Nov 23: pages 200, old Wix URLs 301, AI crawlers 200):
```bash
for p in /teaching-1 /items/x /_files/ugd/50b58f_caed96a1bb484ccf8dcd8a137e6090c7.pdf; do curl -sI "https://luigicaloi.luigicaloi.workers.dev$p" | grep -iE '^(HTTP|location)'; done
```
- Web Analytics: turned on after cutover (step 4).

## 3. Cloudflare DNS zone (done Nov 23, 2026; zone is "pending" until the nameservers change)
- [x] **Add a domain** → `luigicaloi.com` → Free plan.
- [x] AI crawler policies (search, training, agents): **Allow**. Bot Preference Sync (Cloudflare text prepended to robots.txt): **off**. Bot Fight Mode and AI Labyrinth: **off**.
- [x] Deleted the 4 imported Wix records (A `185.230.63.186`, `.171`, `.107`; CNAME `www` → `cdn3.wixdns.net`).
- [x] Worker `luigicaloi` → Domains → custom domains **www.luigicaloi.com** and **luigicaloi.com** attached (Cloudflare creates their DNS records).
- [x] Redirect rule "Redirect from root to WWW": `https://luigicaloi.com/*` → `https://www.luigicaloi.com/${1}`, 301, preserve query string.
- [x] SSL/TLS → Edge Certificates → **Always Use HTTPS = on** (so `http://` is upgraded before the redirect).
- Cloudflare nameservers for this zone: **`marty.ns.cloudflare.com`** and **`tricia.ns.cloudflare.com`**

## 4. Cutover (done Nov 30, 2026)
- [x] Porkbun → luigicaloi.com → **Authoritative nameservers** → delete the Wix ones (`ns4.wixdns.net`, `ns5.wixdns.net`) and enter `marty.ns.cloudflare.com` and `tricia.ns.cloudflare.com`.
- [x] Wait for Cloudflare to mark the zone **Active** (minutes to a few hours). The site switches over automatically: domains, redirect and HTTPS are already configured.
- [x] Turn off the temporary addresses so only www.luigicaloi.com is indexed: add `"workers_dev": false` and `"preview_urls": false` to `wrangler.jsonc` and push.
- [x] Web Analytics for luigicaloi.com (Nov 30): automatic setup. Cloudflare injects its cookie-free beacon into pages for browser visitors (plain `curl` won't show it). Dashboard: Cloudflare → Observability → Analytics → Web analytics.
- [x] Verify (all passed Nov 30):
```bash
curl -sI http://luigicaloi.com | grep -iE '^(HTTP|location)'
curl -sI https://luigicaloi.com | grep -iE '^(HTTP|location)'
curl -sI https://www.luigicaloi.com/ | grep -iE '^HTTP'
curl -sI -A GPTBot https://www.luigicaloi.com/ | grep -iE '^HTTP'
```
Expect 301 → `https://www.luigicaloi.com/`, then 200, and 200 for GPTBot (not 403).

## 5. Wix shutdown (safe now: step 4 verified and WHOIS shows Porkbun)
- [x] Cancel the Wix Premium plan (done Nov 30).
- [x] Close the Wix account (done Nov 30).

## 6. Search engines & AI visibility
- [x] **Google Search Console** (Nov 30): property `https://www.luigicaloi.com/` (URL prefix), already owned via Wix. It stays verified through the `google-site-verification` meta tag carried over from Wix (`site.verification.google` in `src/data/site.ts`; don't remove it). Submitted `sitemap-index.xml` (processed: 3 pages found; old Wix `/sitemap.xml` now 301s to it). Requested indexing for `/`, `/research`, `/teaching`; the live test fetched the new site and detected the ProfilePage structured data. `/research` and `/teaching` had never been indexed under Wix.
- [x] **Bing Webmaster Tools** (Nov 30): site `https://www.luigicaloi.com/` added manually (the import from Google found no sites) and verified with the `msvalidate.01` meta tag (`site.verification.bing` in `src/data/site.ts`; don't remove it). Sitemap `sitemap-index.xml` submitted. Bing's index feeds ChatGPT search and Microsoft Copilot; its **AI Performance** report shows citations in AI answers.
- [x] Run `npm run indexnow` once the site is live (done Nov 30: HTTP 202).
- [x] Profiles ↔ site (Nov 30): Google Scholar, ORCID (`0009-0003-1422-3942`) and RePEc/IDEAS (`pbe1496`) already link to https://www.luigicaloi.com/; the site now links back to them in `sameAs` (plus Insper and LinkedIn) and declares the ORCID iD in its structured data.
- [ ] Around Dec 30, 2026: run the `/seo-geo` audit and GEO spot-check (check that /research and /teaching are indexed; Bing AI Performance).

## Not needed
- **Email:** the domain has no MX records, so no email to migrate. (If you ever want `@luigicaloi.com` addresses, Cloudflare Email Routing is free.)
- **Cloudflare Registrar:** optional later (60+ days after the transfer) to have domain, DNS and hosting in one account. Porkbun is fine to keep.
