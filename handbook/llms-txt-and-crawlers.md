# llms.txt, robots, and AI crawlers

Access control decides whether any of the rest of your work is visible. This page covers who is crawling, what each crawler affects, and what the newer conventions are actually worth.

Crawler names and behaviours change. Verify against vendor documentation before making a decision you care about.

## The crawlers, and what blocking each one costs you

The important distinction is between crawlers that feed **training** and crawlers that feed **answers**. Blocking the first has no effect on whether you get recommended today. Blocking the second removes you from answers.

| Crawler | Operator | Primary role |
|---|---|---|
| `GPTBot` | OpenAI | Training data collection |
| `OAI-SearchBot` | OpenAI | Indexing for search results in ChatGPT |
| `ChatGPT-User` | OpenAI | Fetches a page when a user's request needs it |
| `ClaudeBot` | Anthropic | Crawling for Claude |
| `Claude-User` | Anthropic | User triggered fetch |
| `PerplexityBot` | Perplexity | Indexing for Perplexity answers |
| `Perplexity-User` | Perplexity | User triggered fetch |
| `Googlebot` | Google | Search index, which also feeds AI Overviews |
| `Google-Extended` | Google | Controls use in Gemini training, not indexing |
| `Bingbot` | Microsoft | Search index, which feeds Copilot |
| `Applebot` / `Applebot-Extended` | Apple | Search, and separately training |
| `CCBot` | Common Crawl | Open dataset used by many parties |
| `Amazonbot`, `Bytespider`, `meta-externalagent` | Various | Mixed indexing and training |

Two points that catch people out:

**Blocking `Google-Extended` does not remove you from AI Overviews.** AI Overviews are built from the normal search index, which is `Googlebot`. Google-Extended governs Gemini training use.

**Blocking `GPTBot` does not remove you from ChatGPT answers.** Search results inside ChatGPT come from `OAI-SearchBot` and live fetches. Teams that intended to opt out of training often block the wrong agent, or block both and lose the visibility they wanted.

## A sensible default

If you want to be recommended by AI assistants, allow the answer crawlers and decide separately about training.

```
# Allow answer engines to see the site
User-agent: OAI-SearchBot
Allow: /

User-agent: PerplexityBot
Allow: /

User-agent: ClaudeBot
Allow: /

User-agent: Googlebot
Allow: /

User-agent: Bingbot
Allow: /

# Optional: opt out of training crawls while staying visible in answers
User-agent: GPTBot
Disallow: /

User-agent: CCBot
Disallow: /
```

Keep your normal rules for admin paths and duplicate URLs. Nothing here replaces standard robots hygiene.

## llms.txt

`llms.txt` is a proposed convention: a markdown file at your root that points a language model at your most useful pages, with short descriptions.

```
# Example Co

> One line describing what the business does.

## Core pages
- [Pricing](https://example.com/pricing): plans, limits, and what is included
- [Docs](https://example.com/docs): how the product works
- [Comparisons](https://example.com/compare): honest comparisons with alternatives

## Policies
- [Terms](https://example.com/terms)
- [Privacy](https://example.com/privacy)
```

**Honest status:** no major engine has publicly confirmed that it uses `llms.txt` as a ranking or retrieval input. It costs almost nothing to publish, it is harmless, and it forces a useful exercise: deciding which ten pages actually represent your business. Publish it for those reasons, not because it is a confirmed lever.

There is a longer walkthrough on the blog: [the llms.txt file, explained](https://answerrank.so/llms-txt-file-guide).

## Rendering and access

- Serve your key facts in HTML, not only after client side JavaScript. Several AI crawlers do not execute scripts.
- Do not gate commercially important content behind interstitials or cookie walls that block crawlers.
- Keep response times reasonable. Slow servers reduce how much of your site gets fetched.
- Check server logs for the agents above. If you have never seen `OAI-SearchBot` or `PerplexityBot`, something in your stack may be blocking them, and a CDN bot rule is the usual culprit.

## The decision to make deliberately

Some publishers have real reasons to block training crawlers. That is a legitimate choice about your intellectual property.

What is rarely deliberate is blocking the answer crawlers by accident through a blanket bot rule, then wondering why competitors get recommended. Audit the rules you actually have rather than the ones you think you have.

---

Next: [Citations and authority](citations-and-authority.md) · Back to [documentation index](../README.md)
