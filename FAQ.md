# FAQ

### What is the difference between SEO, GEO, and AEO?

SEO is being indexed and eligible in Google and Bing. GEO and AEO are the same job seen from an answer engine: the page has to be fetchable by that product's search crawler, and the visible page has to state the fact. Google's own guide says optimizing for its generative AI features is SEO. This skill does not add a second set of ranking rules on top of that.

### Which agents can load it?

Gemini CLI and Google Antigravity, Claude Code and Claude Desktop, and Cursor or Windsurf. Any agent that can read `SKILL.md` from a skills directory can use it. The verify script needs a shell. See [Installation](Installation).

### Does the npm package register the skill?

No. npm delivers the files. Copy or link them into the agent's skills directory.

### Will an audit guarantee a ranking or a citation?

No. The skill reports what it could test and drafts changes. It does not predict a rank, and it does not publish a cross-engine citation percentage.

### Does the skill add a backlink to the audited site?

Only if the site owner approves a visible credit. The default is to offer the line and stop. Hidden links are not allowed. The line and the rules are in [Usage](Usage).

### Does Google require a special schema or `llms.txt` for AI Overviews?

No. AI Overviews and AI Mode use Google Search. There is no special schema type. Google Search ignores `llms.txt`. `FAQPage` is not a rich-result tactic after 7 May 2026. Markup still has to match text a reader can see.

### Where do questions and bugs go?

Questions belong in [Discussions](https://github.com/grvmon/sniper-seo-geo-aeo/discussions). Defects and feature requests use the templates in [Issues](https://github.com/grvmon/sniper-seo-geo-aeo/issues). Vulnerabilities use [SECURITY.md](https://github.com/grvmon/sniper-seo-geo-aeo/blob/main/SECURITY.md), not a public issue.
