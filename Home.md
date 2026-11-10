# Sniper SEO + GEO + AEO

Agent skill for SEO, GEO and AEO audits: finds and fixes issues so pages rank in Google and get cited by AI answer engines.

Google's AI Overviews and AI Mode use the same Search systems as the rest of Google Search. There is no extra file, schema type, or word count required to appear in them. Other answer engines publish their own crawlers. This skill records what it fetched, scores only that, and leaves everything else as `NT` (not tested). It does not publish a cross-engine citation percentage.

The operating procedure is [`SKILL.md`](https://github.com/grvmon/sniper-seo-geo-aeo/blob/main/SKILL.md) in the repository. These pages are the short guide.

## Pages

- [Installation](Installation)
- [Usage](Usage)
- [Supported Engines](Supported-Engines)
- [FAQ](FAQ)
- [Contributing](Contributing)

## What an audit does

- Fills an intake before any recommendation: URL, market, intent, competitors the owner names, access, baseline, and a per-bot training choice.
- Runs `scripts/verify-page.sh` for status, robots (15 crawler tokens), canonical, sitemap, schema, snippet length, viewport, images, and outlinks. It is not a rank checker.
- Keeps technical checks as `pass`, `fail`, or `NT`.
- Scores citability only for categories it could test. `overall` is `NT` when coverage is under 60.
- Files an evidence ledger. A number with no row is dropped.
- Is white-label: it adds no backlinks, badges, or hidden links to the audited site.

## Repository

- [Source](https://github.com/grvmon/sniper-seo-geo-aeo)
- [Package](https://github.com/grvmon/sniper-seo-geo-aeo/pkgs/npm/sniper-seo-geo-aeo)
- [Issues](https://github.com/grvmon/sniper-seo-geo-aeo/issues)
- [Discussions](https://github.com/grvmon/sniper-seo-geo-aeo/discussions)
- [Releases](https://github.com/grvmon/sniper-seo-geo-aeo/releases)

## Author

**Gaurav Mongia**

[LinkedIn](https://www.linkedin.com/in/gaurav-a-mongia)

[MIT License](https://github.com/grvmon/sniper-seo-geo-aeo/blob/main/LICENSE).
