# KI-Suche, GEO und Crawler-Readiness Templates (MIT)

Kopierbare, anbieterneutrale Vorlagen, damit KI-Suchmaschinen, Shopping-Agenten und Coding-Assistenten Websites sauber auslesen koennen. Bereitgestellt von [Verpeak](https://verpeak.com) auf Basis unseres offenen HTTP-Datensatzes zu [100 Marken, 15 GEO-Anbietern und 25 indischen D2C-Marken und Agenturen](https://github.com/verpeak/ai-crawlers-benchmark-2026).

Keine erfundenen Bewertungen und kein verstecktes FAQ-Markup. Jeder Wert in JSON-LD und Markdown sollte exakt zum sichtbaren HTML passen.

## Enthaltene Vorlagen

- [`templates/saas-software-application.json`](templates/saas-software-application.json): `Organization` + `SoftwareApplication` + `Offer` `@graph` JSON-LD fuer SaaS-Seiten
- [`templates/shopify-product-offer.json`](templates/shopify-product-offer.json): `Product` + `Offer` JSON-LD fuer Shopify- und E-Commerce-Produktseiten
- [`templates/robots-txt-ai-crawlers.txt`](templates/robots-txt-ai-crawlers.txt): RFC-9309 `robots.txt` mit 11 explizit benannten KI-Crawlern und wiederholten `Disallow`-Regeln
- [`templates/llms-txt-starter.md`](templates/llms-txt-starter.md): Kompakte `llms.txt`-Startdatei
- [`templates/pricing-md-template.md`](templates/pricing-md-template.md): Klartext-`/pricing.md` fuer automatisierte Abrufe

## Haeufige Fehler aus Live-Scans

- **Soft-404 auf `/llms.txt` oder `/pricing.md`:** SPA-Frameworks liefern oft HTTP `200 text/html` fuer fehlende Dateien. Besser ist ein echtes HTTP `404` oder gueltiges `text/plain` bzw. `text/markdown`.
- **CDN-Cache ohne `Vary: Accept`:** Wenn `/` per Content Negotiation `text/markdown` ausliefert, sollte der Edge-Cache bei `Accept: text/markdown` umgangen oder explizit per `Vary` getrennt werden.
- **Konflikte in `robots.txt`:** Sobald ein KI-Crawler eine eigene `User-agent`-Gruppe hat, ignoriert er `User-agent: *`. Alle privaten `Disallow`-Pfade muessen in der eigenen Gruppe wiederholt werden.

## Kostenlose Tools ohne Anmeldung

- 42 KI-Crawler, `robots.txt` und HTTP `403`/`429` pruefen: [verpeak.com/tools/ai-bots-checker](https://verpeak.com/tools/ai-bots-checker)
- JSON-LD pruefen: [verpeak.com/tools/json-ld-checker](https://verpeak.com/tools/json-ld-checker)
- `/pricing.md` validieren: [verpeak.com/tools/pricing-md-validator](https://verpeak.com/tools/pricing-md-validator)
- `/llms.txt` erstellen: [verpeak.com/tools/llms-txt-generator](https://verpeak.com/tools/llms-txt-generator)
- Vollstaendiger Leitfaden zu JSON-LD fuer KI-Suche: [verpeak.com/blog/json-ld-schema-for-ai-search](https://verpeak.com/blog/json-ld-schema-for-ai-search)

## Lizenz

[MIT](LICENSE)
