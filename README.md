# AI Search, GEO & Crawler Readiness Templates (MIT)

Copy-paste, vendor-neutral starter templates for making websites readable by AI search engines, shopping agents, and coding assistants. Built and maintained by [Verpeak](https://verpeak.com?utm_source=github&utm_medium=readme&utm_campaign=github-jsonld-templates) after scanning [100 brands, 15 GEO vendors, and 25 Indian D2C brands and agencies](https://github.com/verpeak/ai-crawlers-benchmark-2026).

No fabricated ratings, no hidden FAQ markup, and no fake review fields. Keep every JSON-LD and Markdown value synchronized with visible page HTML.

[Deutsch (README.de.md)](README.de.md)

## Included Files

- [`templates/saas-software-application.json`](templates/saas-software-application.json): `Organization` + `SoftwareApplication` + `Offer` `@graph` JSON-LD for SaaS homepages and pricing pages
- [`templates/shopify-product-offer.json`](templates/shopify-product-offer.json): `Product` + `Offer` JSON-LD for ecommerce/Shopify PDPs (matches visible currency, price, and availability)
- [`templates/robots-txt-ai-crawlers.txt`](templates/robots-txt-ai-crawlers.txt): RFC 9309 `robots.txt` explicitly naming 11 major AI crawlers while repeating private `Disallow` paths
- [`templates/llms-txt-starter.md`](templates/llms-txt-starter.md): Minimal `llms.txt` starter file with clean Markdown links
- [`templates/pricing-md-template.md`](templates/pricing-md-template.md): Plain-text `/pricing.md` template for agent retrieval

## Common Traps Observed in Live Scans

- **Soft-404 `/llms.txt` or `/pricing.md`:** SPA frameworks often return HTTP `200 text/html` for missing files. Return real HTTP `404` or serve `text/plain` / `text/markdown`.
- **Edge cache ignoring `Vary: Accept`:** If you serve `text/markdown` on `/` via content negotiation, bypass your CDN cache when `Accept` contains `text/markdown` (or configure explicit `Vary` handling) so HTML and Markdown never leak into each other.
- **Conflicting `robots.txt` rules:** Naming an AI crawler in its own `User-agent:` group causes it to ignore `User-agent: *`. Repeat every private `Disallow:` line inside the named group.
- **Unmatched prices:** Do not put one price in JSON-LD and a different price in visible HTML or `/pricing.md`.

## Free Validation Tools (No Login)

- Check 42 AI crawlers, `robots.txt`, and HTTP `403`/`429` WAF blocks: [verpeak.com/tools/ai-bots-checker](https://verpeak.com/tools/ai-bots-checker?utm_source=github&utm_medium=readme&utm_campaign=github-jsonld-templates)
- Validate JSON-LD schema: [verpeak.com/tools/json-ld-checker](https://verpeak.com/tools/json-ld-checker?utm_source=github&utm_medium=readme&utm_campaign=github-jsonld-templates)
- Validate `/pricing.md`: [verpeak.com/tools/pricing-md-validator](https://verpeak.com/tools/pricing-md-validator?utm_source=github&utm_medium=readme&utm_campaign=github-jsonld-templates)
- Build `/llms.txt`: [verpeak.com/tools/llms-txt-generator](https://verpeak.com/tools/llms-txt-generator?utm_source=github&utm_medium=readme&utm_campaign=github-jsonld-templates)
- Full JSON-LD guide: [verpeak.com/blog/json-ld-schema-for-ai-search](https://verpeak.com/blog/json-ld-schema-for-ai-search?utm_source=github&utm_medium=readme&utm_campaign=github-jsonld-templates)

## License

[MIT](LICENSE)

**Skill Registry Listing:** [SkillsDirectory (Grade A, 100/100)](https://www.skillsdirectory.com/skills/verpeak-ai-search-readiness)
