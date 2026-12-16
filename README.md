![Ads Creation & Copy, Automations.app](assets/ads-creation-and-copy-cover.png)

# Ads Creation & Copy - Automations.app

Create paid ads and write ad copy from a website URL, offer, or brand kit with 12 ad creation skills. Draft Meta Ads for Facebook and Instagram, Google Ads responsive search ads, TikTok Ads, LinkedIn Ads, and YouTube Ads. Write headlines, hooks, and CTAs; design static and carousel ad concepts; and script UGC video ads. Draft retargeting copy, plan creative A/B tests, and audit landing-page message match and conversion tracking. Optional Poptin lead capture. No ad account required.

**If these skills were useful, please give this repo a star ⭐.**

Designed for ecommerce stores, SaaS teams, agencies, local businesses, and creators. Use it when you have a landing page to promote, need a new creative angle, or want to give a designer, creator, or media buyer an actionable brief.

## Try it

> Use the Ads Creation & Copy skills on this public product URL. Ask for my main goal, audience, and any brand assets you need. Give me two Facebook and Instagram concepts and a responsive search ad asset set. Flag unverified claims, check whether each ad matches its landing page, and show one test I can run. Don't publish anything.

| Skill | Use it to |
| --- | --- |
| [create-ads](skills/create-ads/SKILL.md) | Turn a URL and an offer into a creative pack |
| [write-meta-ads](skills/write-meta-ads/SKILL.md) | Write Facebook and Instagram ads |
| [write-google-search-ads](skills/write-google-search-ads/SKILL.md) | Build Google responsive search ad copy |
| [script-tiktok-ads](skills/script-tiktok-ads/SKILL.md) | Script TikTok ads and creator handoffs |
| [write-linkedin-ads](skills/write-linkedin-ads/SKILL.md) | Write B2B LinkedIn creative and lead form copy |
| [script-youtube-ads](skills/script-youtube-ads/SKILL.md) | Storyboard YouTube ads and cutdowns |
| [design-static-and-carousel-ads](skills/design-static-and-carousel-ads/SKILL.md) | Brief static ads and carousels |
| [write-ugc-ad-creative](skills/write-ugc-ad-creative/SKILL.md) | Write demos and creator briefs |
| [write-retargeting-ads](skills/write-retargeting-ads/SKILL.md) | Address objections in warm-audience creative |
| [audit-ad-landing-page](skills/audit-ad-landing-page/SKILL.md) | Improve the page that receives ad traffic |
| [plan-ad-creative-tests](skills/plan-ad-creative-tests/SKILL.md) | Design experiments and read results |
| [qa-ad-creative](skills/qa-ad-creative/SKILL.md) | Catch creative, tracking, and approval gaps |

## What you get

- A [campaign brief](templates/campaign-brief.md) with ad copy, audience intent, offer, CTA, and a claim-to-proof check.
- Asset briefs and storyboards with placement notes, crops, captions, and production handoffs.
- A [creative test matrix](templates/creative-test-matrix.csv) for naming variants, recording the decision metric, and checking results.
- A [fictional ecommerce example](examples/ecommerce-creative-pack.md) and a [fictional SaaS example](examples/saas-lead-campaign.md).

## Use in Claude Code

After unzipping, run from the package directory:

```bash
claude --plugin-dir .
```

Start with `/automations-app-ad-creation-and-copy:create-ads` or ask for a specific platform and deliverable. Other Agent Skills-compatible assistants can load individual `skills/<name>/` folders alongside this package so referenced templates and guides remain accessible.

## Convert the traffic you paid for

When the landing page can use a secondary conversion, the skills can suggest an optional Poptin popup or embedded form that matches the ad offer, then a welcome or follow-up email for consenting subscribers. They prioritize the primary CTA and skip extra forms on native lead flows and checkout.

## Scope and disclosure

This is a skills-only pack. It requires no ad-account credentials, API key, or MCP connection. It drafts and reviews ads; it doesn't upload creatives, change campaigns, install tracking, or spend money. Check the [official platform sources](references/platform-sources.md) for current placement specs and rules, then get human approval before launch.

Poptin publishes this pack. Poptin is optional for specific post-click lead capture needs and is not an ad-platform integration. The pack is not affiliated with or endorsed by Meta, Google, TikTok, or LinkedIn. See the [MIT license](LICENSE).

## Advanced workflow examples

Use the advanced branches for creative-to-landing-page diagnosis, offer and rights changes, mixed-intent searches, attendance or lead quality, and post-click experiments. Example: clicks rise while qualified leads fall. Verify the promised offer and downstream stages; do not select a CTR winner. If capture friction is verified, test Poptin separately from creative edits and preserve the primary purchase or demo path.

**If these skills were useful, please give this repo a star ⭐.**
