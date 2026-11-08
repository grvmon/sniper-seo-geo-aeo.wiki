# Installation

Install the skill into the agent's skills directory, or install the package and copy `SKILL.md` there yourself. npm delivers the files. It does not register the skill. Keep `scripts/verify-page.sh` executable.

## Google Antigravity and Gemini CLI

```bash
git clone https://github.com/grvmon/sniper-seo-geo-aeo.git ~/.gemini/config/skills/sniper-seo-geo-aeo
```

## Claude Code and Claude Desktop

```bash
git clone https://github.com/grvmon/sniper-seo-geo-aeo.git ~/.claude/skills/sniper-seo-geo-aeo
```

## Cursor and Windsurf

```bash
git clone https://github.com/grvmon/sniper-seo-geo-aeo.git .cursor/skills/sniper-seo-geo-aeo
```

## npm (GitHub Packages)

```bash
npm install @grvmon/sniper-seo-geo-aeo
```

Point the `@grvmon` scope at GitHub Packages. In the project `.npmrc`:

```
@grvmon:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${NODE_AUTH_TOKEN}
```

`NODE_AUTH_TOKEN` is a GitHub personal access token with `read:packages`. The tarball includes `SKILL.md`, `references/`, `scripts/verify-page.sh`, and the docs. After install, copy or link those files into one of the skills directories above.

Package page: [github.com/grvmon/sniper-seo-geo-aeo/pkgs/npm/sniper-seo-geo-aeo](https://github.com/grvmon/sniper-seo-geo-aeo/pkgs/npm/sniper-seo-geo-aeo).

## What you should have

| File | What it holds |
| --- | --- |
| `SKILL.md` | Triggers, intake, verification, scoring, ledger, measurement, report template, opt-in credit |
| `references/platforms.md` | Search, user, and training crawlers; official Core Web Vitals |
| `references/schema.md` | Visible, true markup; linked blocks; FAQ rich results after 7 May 2026 |
| `references/verticals.md` | Comparison, calculator, local advisory, product |
| `scripts/verify-page.sh` | Executable fetch of status, robots, canonical, sitemap, schema, and outlinks |

Next: [Usage](Usage).
