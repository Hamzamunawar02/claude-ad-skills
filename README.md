# Claude Ad Skills

12 free Claude skills that turn one product URL into ads for Meta, Google, TikTok, LinkedIn and YouTube. They write the copy, script the videos, brief the creative and check everything before launch.

**12 skills · MIT license · 5 ad platforms · no ad account needed**

📘 **Full guide with prompts for every skill:** [12 Free Claude Ad Skills: The Complete Guide](https://zealous-oyster-a1d.notion.site/12-Free-Claude-Ad-Skills-The-Complete-Guide-4387ca2506db816e8c2af31ff5c1e17e)

## Install

### Claude Code

```bash
npx skills add Hamzamunawar02/claude-ad-skills
```

One skill only:

```bash
npx -y skills add Hamzamunawar02/claude-ad-skills --skill write-meta-ads --agent claude-code
```

### Claude app (web and desktop)

1. Download [`dist/12-claude-ad-skills-upload-ready.zip`](dist/12-claude-ad-skills-upload-ready.zip) and unzip it. You get 12 small zips, one per skill.
2. Open your Claude settings and find the Skills section.
3. Upload one zip at a time, then toggle each skill on.
4. Start a new chat and ask: `Use create-ads on [your URL]`.

### Claude Code plugin

Clone this repo, then run from its folder:

```bash
claude --plugin-dir .
```

## Start in 60 seconds

1. Install the pack.
2. Open a new chat and paste your landing page URL.
3. Type: `Use create-ads on this page. My goal is [purchase or lead].`
4. Pick the angle you like, then ask for that platform's ads.

## The 12 skills

| You need | Run this skill | Platform |
| --- | --- | --- |
| A full creative pack from a URL | [create-ads](skills/create-ads/SKILL.md) | Any channel |
| Facebook and Instagram ads | [write-meta-ads](skills/write-meta-ads/SKILL.md) | Meta |
| Responsive search ad copy | [write-google-search-ads](skills/write-google-search-ads/SKILL.md) | Google Search |
| B2B ads and Lead Gen Forms | [write-linkedin-ads](skills/write-linkedin-ads/SKILL.md) | LinkedIn |
| A TikTok ad script | [script-tiktok-ads](skills/script-tiktok-ads/SKILL.md) | TikTok |
| A YouTube ad script | [script-youtube-ads](skills/script-youtube-ads/SKILL.md) | YouTube |
| A UGC demo and creator brief | [write-ugc-ad-creative](skills/write-ugc-ad-creative/SKILL.md) | Reels, TikTok, Shorts |
| Static and carousel concepts | [design-static-and-carousel-ads](skills/design-static-and-carousel-ads/SKILL.md) | Static, carousel |
| Ads for visitors and cart abandoners | [write-retargeting-ads](skills/write-retargeting-ads/SKILL.md) | Warm audiences |
| The next creative test, or a winner call | [plan-ad-creative-tests](skills/plan-ad-creative-tests/SKILL.md) | A/B tests |
| A check before launch | [qa-ad-creative](skills/qa-ad-creative/SKILL.md) | Pre-launch |
| Fixes for the page your ads send to | [audit-ad-landing-page](skills/audit-ad-landing-page/SKILL.md) | Post-click |

Also inside: a [campaign brief template](templates/campaign-brief.md), a [creative test matrix](templates/creative-test-matrix.csv), [official platform spec links](references/platform-sources.md) and two fictional worked examples in [examples/](examples/).

## What it will not do

- Upload creatives or change campaigns
- Install tags or pixels on your site
- Move a budget or spend money
- Invent reviews, ratings, results or testimonials

Every platform changes its limits. Check the current spec pages and get your own approval before launch.

## Credits and license

The skills were created and published by [Poptin](https://www.poptin.com/) in [email-marketing-skills-hub/ads-creation-and-copy-skills](https://github.com/email-marketing-skills-hub/ads-creation-and-copy-skills) under the [MIT license](LICENSE). This repo is an imported copy with the full original history. The skill files are unchanged. This README, the guide and the upload-ready zip were added by Hamza Munawar.

Most skills suggest an optional Poptin signup form after the click. You can skip those tips. The ad work does not depend on them.

This pack is not affiliated with or endorsed by Meta, Google, TikTok, LinkedIn or YouTube.

## About

Packaged by **Hamza Munawar**, paid media specialist for Google, Meta and TikTok ads.
[LinkedIn](https://linkedin.com/in/hamza39) · [heyhamza.co](https://heyhamza.co)
