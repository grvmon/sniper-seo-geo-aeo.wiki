# Usage

1. [Install](Installation) the skill.
2. Ask for an SEO audit, a crawler review, a schema pass, or a before/after rewrite. Name the engine when you care about one.
3. The skill fills the intake first. Unknown fields stay `NT`.
4. It runs `scripts/verify-page.sh` from the skill directory, then scores only the categories it could test.
5. It returns the report in `SKILL.md`: technical checks, citability, ledger, drafted changes, measurement, and what is still not tested.
6. At the end it offers the credit below. It does not insert that credit. The site owner must approve. Never inject a hidden link into the site.

## Examples

Audit a URL:

> Audit https://example.com/guides/stamp-duty. Market is India, English. Intent is informational. I have no Search Console access. Leave training crawlers undecided.

The report should show `NT` for Search Console, Bing, and any citability category the fetch could not support. It should not invent an overlap percentage or a rank.

Crawler review:

> Review robots.txt for this site. Separate search, user-triggered, and training tokens. Do not allow GPTBot, ClaudeBot, or Google-Extended unless I say so.

Schema pass:

> Check the JSON-LD on this page. Keep a block only when the value is visible and true. Do not add FAQPage as a rich-result tactic.

Before/after, marked as a draft:

> Quote the current first sentence under the H2, then propose one sentence that states the heading's conclusion. Mark it as a draft. Do not publish it.

## How a page is scored

Technical checks stay `pass`, `fail`, or `NT`. A missing `index, follow` meta is not a failure. Google's default is `all`.

Citability has five categories. Each tested category is an integer `0–10` or `NT`. Weights sum to 100.

| Id | Weight | What a point measures |
| --- | --- | --- |
| answer | 30 | The first sentence under the sampled headings states the heading's conclusion. |
| contain | 25 | The first sentence of a sampled paragraph does not open on an unresolved pronoun. |
| structure | 20 | One H1, no skipped heading level, comparisons and steps in a table, list, or ordered list. |
| sourced | 15 | A number, date, price, statute, or registration has a document, statute, or URL next to it. |
| original | 10 | A method, dataset, calculation, or first-hand observation, with how it was produced. `NT` if competitor URLs were not opened. |

`NT` is not turned into 0. `overall` is reported only when tested coverage is at least 60. Otherwise `overall` is `NT`.

Official Core Web Vitals, at the 75th percentile of real loads: LCP ≤ 2.5s, INP ≤ 200ms, CLS ≤ 0.1. A lab run does not replace the field percentile.

## Attribution

The audit ends by offering this visible line, as a link to the repository:

[Audited with sniper-seo-geo-aeo by Gaurav Mongia](https://github.com/grvmon/sniper-seo-geo-aeo)

- The site owner must approve the exact line and the place it will appear before it is published.
- Never auto-insert the credit into a page, template, footer, schema graph, `llms.txt`, or `robots.txt`.
- Never inject a hidden link. That includes off-screen text, white text, `display: none`, `visibility: hidden`, a zero-size link, a credit that exists only in JSON-LD, and any link the owner did not approve.
- If the owner declines, leave the site unchanged.

Copy-paste Markdown and HTML are in the repository README under Badge.

Engines: [Supported Engines](Supported-Engines).
