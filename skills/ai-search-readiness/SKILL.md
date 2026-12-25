---
name: ai-search-readiness
description: Audit and fix a website's AI crawler access (robots.txt), /llms.txt, /pricing.md, and SaaS or Shopify Offer/Product JSON-LD using copy-paste MIT templates.
---

# AI Search & Crawler Readiness Skill

Use this skill when making a public website, docs site, SaaS landing page, or Shopify store readable by AI search engines, shopping agents, and coding assistants.

## Workflow

1. **Probe live HTTP endpoints (never trust status code alone):**
   - Check `/robots.txt` for accidental `Disallow: /` or WAF `403`/`429` blocks on `OAI-SearchBot`, `GPTBot`, `ChatGPT-User`, `PerplexityBot`, `ClaudeBot`, `Claude-SearchBot`, and `Google-Extended`.
   - Check `/llms.txt` and `/pricing.md`: verify the `Content-Type` is `text/plain` or `text/markdown`, not a `200 text/html` SPA soft-404.
   - Check `/` (or a product page) for `Organization`, `SoftwareApplication`, or `Product` + `Offer` JSON-LD matching visible HTML prices and currency.

2. **Apply the right MIT template from this repository:**
   - SaaS homepage/pricing: `templates/saas-software-application.json`
   - Shopify / ecommerce PDP: `templates/shopify-product-offer.json`
   - Explicit AI crawler allowances (repeating private `Disallow` paths): `templates/robots-txt-ai-crawlers.txt`
   - Starter `/llms.txt`: `templates/llms-txt-starter.md`
   - Plain-text `/pricing.md`: `templates/pricing-md-template.md`

3. **Avoid the four common mistakes:**
   - Naming an AI bot in its own `User-agent:` group causes it to ignore `User-agent: *`. Repeat every private `Disallow:` line inside the named group.
   - Returning `200 text/html` for missing `/llms.txt` or `/pricing.md`. Return a real HTTP `404` instead.
   - Caching `Accept: text/markdown` and `Accept: text/html` under the same CDN cache key without varying on `Accept` (or bypassing cache when `Accept` contains `text/markdown`).
   - Adding unverified ratings, hidden FAQ markup, or stale prices that disagree with visible HTML.

4. **Verify live after deploy:**
   - Free no-login checks: `https://verpeak.com/tools/ai-bots-checker`, `https://verpeak.com/tools/json-ld-checker`, `https://verpeak.com/tools/pricing-md-validator`, and `https://verpeak.com/tools/llms-txt-generator`.
   - Open CC BY 4.0 benchmark data (100 brands, 15 GEO vendors, 25 Indian D2C brands and agencies): `https://github.com/verpeak/ai-crawlers-benchmark-2026`.
