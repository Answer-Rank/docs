# AnswerRank Auto AEO for WordPress

A free WordPress plugin that writes research driven articles optimised for AI answer engines and traditional search, using your own API keys.

- Download and full detail: [answerrank.so/wordpress-plugin](https://answerrank.so/wordpress-plugin)
- Source: [github.com/Answer-Rank/answerrank-auto-aeo](https://github.com/Answer-Rank/answerrank-auto-aeo)
- Licence: GPLv2 or later
- Requires: WordPress 6.4 or newer, PHP 8.1 or newer

## What it does

The plugin takes a topic and produces a complete article the way an editorial team would: research before planning, planning before drafting, and editing after both. In practice that means the subject is researched with real sources, the outline is built to answer rather than pad, the draft follows the house style you saved, and two editorial passes follow, one for readability and one for SEO and AEO.

House standards are applied to everything it produces: short readable sentences, no repetition or filler, no unsupported superlatives, keywords at a natural density, and claims tied to real sources rather than invented ones.

## Output

Articles are built from native WordPress core blocks: paragraphs, headings, lists, tables, quotes, images, details, and groups. There is no custom block and nothing breaks if you deactivate the plugin. On classic editor sites, articles are stored as plain HTML.

Article, FAQPage, and HowTo schema are generated and stored on the post.

## Working with your existing SEO plugin

Meta titles and descriptions are written into Yoast SEO, Rank Math, All in One SEO, SEOPress, The SEO Framework, or Slim SEO, whichever is active, so you edit them where you already expect to.

When one of those is active, the plugin stops outputting its own Article markup, so your pages never ship two competing schema graphs.

It also cooperates with Polylang and WPML for language assignment, and purges WP Rocket, LiteSpeed, W3 Total Cache, SG Optimizer, and WP-Optimize for each published post.

## Costs

You bring your own OpenRouter key for writing and an optional fal.ai key for images. You pay those providers directly for what you use. There is no plugin subscription and no per article fee.

## Expand your AEO with AnswerRank

The plugin writes. AnswerRank decides what is worth writing.

Connect your account and the buyer questions where AI assistants are not yet recommending you flow into the plugin's topic queue, so every article aims at a measured gap rather than a guess. The plugin writes without an account too.

Settings to enter in WordPress:

| Field | Value |
|---|---|
| API key | Your key from the AnswerRank app |
| Base URL | `https://answerrank.so/api/v1` |
| Brand | Chosen from the list once the key validates |

Endpoint detail is in [the API reference](api.md).

## Installing

1. Download the zip from [answerrank.so/wordpress-plugin](https://answerrank.so/wordpress-plugin)
2. In WordPress, open Plugins, Add New, Upload Plugin
3. Activate, then open the plugin settings
4. Add your keys and save a context profile describing your brand and author identity
5. Generate your first article, or queue topics and enable autopilot

Nothing generates until a context profile exists. That is deliberate, since the profile is what stops articles sounding generic.

---

Related: [API reference](api.md) · [Content Gaps](../docs/content-gaps.md) · Back to [documentation index](../README.md)
