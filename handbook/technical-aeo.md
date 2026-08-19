# Understanding technical AEO

Answer engine optimization (AEO) is the work of being named when an AI assistant answers a question. Generative engine optimization (GEO) is the same craft described from the engine's side. In practice the terms are used interchangeably, and this handbook treats them as one subject.

This page is the foundation. The rest of the handbook goes deeper on each part.

## How an answer gets built

Understanding the pipeline tells you where you can intervene. A modern answer engine does roughly five things when someone asks a buying question.

**1. It interprets the question.** The user's phrasing is expanded into the underlying intent. "Best crm for a tiny team" becomes a search for small business CRM comparisons, pricing, and limits.

**2. It retrieves.** The engine issues its own searches, usually several, and pulls a set of candidate pages. Some engines use a live web index, some use a partner index, some blend a trained model's knowledge with fresh retrieval.

**3. It reads and ranks passages.** Not pages. Passages. The engine extracts the specific chunks that answer the question and weighs them for relevance and reliability.

**4. It synthesises.** It writes a short answer from the passages it trusts most, and names the brands that survive that filter.

**5. It cites.** Most engines attach sources. Those citations are the visible trace of step three.

Every leverage point in AEO maps to one of those steps. You cannot influence step one. You can influence what exists to be retrieved, how easy your content is to extract, and how much corroboration supports the claim that you are a good answer.

## The four levers that actually matter

### Retrievability

If your page cannot be fetched and parsed, nothing else matters.

- Server rendered content, or content that survives without JavaScript execution. Some AI crawlers do not run JavaScript at all.
- No blocking of the crawlers you want. See [llms.txt, robots, and AI crawlers](llms-txt-and-crawlers.md).
- Sane performance. Slow pages get dropped from crawl budgets.
- Clean, stable URLs and a working sitemap.

### Extractability

Engines lift passages. Make your passages easy to lift.

- Answer the question in the first two or three sentences under the heading that asks it.
- One idea per paragraph. Long, clause heavy paragraphs get skipped in favour of a competitor's clean one.
- Question shaped headings that match how people ask.
- Facts in text, not in images. A price inside a graphic does not exist to an engine.
- Tables for comparisons, lists for sequences.

Full detail in [Content structure for AI answers](content-structure.md).

### Corroboration

This is the lever most teams underuse, and it is usually the strongest.

Engines weigh whether other sources agree that you are a credible answer. That includes review platforms, comparison articles, directories, forums, and coverage. A claim you make about yourself is weak evidence. The same claim, reflected on pages the engine already trusts, is strong evidence.

Full detail in [Citations and authority](citations-and-authority.md).

### Machine readable identity

Engines need to know what you are, not just what you say.

- Consistent business name, contact details, and category everywhere they appear
- Structured data that matches the visible content, covered in [Schema and structured data](schema-and-structured-data.md)
- An about page that states plainly who runs the business and since when
- Author identity on content, where a human actually wrote it

## What is different from classic SEO

Position does not exist. There is no first place inside a paragraph, so the goal shifts from ranking above someone to being included alongside them. Often two or three brands are named, and being one of them is the whole win.

Passage quality beats page authority more often than in classic search. A specific, well structured page from a small site can be quoted over a vague page from a large one, because the engine needs an extractable answer, not a popular URL.

Absence is invisible. No impression, no click, no analytics line. This is why measurement has to be deliberate rather than passive.

The unit of competition is the question, not the keyword. A keyword can be split into a dozen real questions, each with its own winner.

More in [AEO vs SEO](aeo-vs-seo.md).

## A realistic sequence of work

For most teams, in this order:

1. **Fix retrievability.** One afternoon of technical checks. Confirm crawlers can reach the content and that key facts survive without JavaScript.
2. **Restructure your five highest intent pages.** Pricing, the main product or service page, the comparison page, and two more that answer real questions. Answer first, plain text facts, real FAQ.
3. **Add schema that matches the content.** Organization, Product or Service, FAQPage where the questions are genuine.
4. **Fix identity consistency.** Name, address, phone, and category across every directory and profile.
5. **Start corroboration.** Pick the three most cited third party pages in your category and pursue inclusion honestly. Start collecting specific reviews.
6. **Publish against unowned questions.** Find questions with demand and no good answer, then answer them better than anyone.
7. **Measure, then repeat.** See [Measuring AEO](measuring-aeo.md).

Steps one to four are days of work with fast feedback. Steps five and six take months and are what actually separates brands after a year.

## Things that do not work

**Keyword stuffing.** Density is not a ranking dial for a language model. Repetition makes a passage worse to quote, not better.

**Publishing volume without structure.** Fifty thin pages perform worse than five complete ones, because thin pages fail the passage test and drag your quality signals down.

**Claiming authority you do not have.** Invented credentials and fabricated statistics are the fastest way to become the brand an engine learned to distrust, and they are easy to check.

**Blocking every AI crawler by default.** A blanket block protects nothing you own while removing you from the answers that recommend brands. Decide per crawler, and know which ones affect answers rather than training.

**Chasing one engine.** Coverage differs. Optimising exclusively for one assistant leaves the others alone with your competitor.

## Where AnswerRank fits

The handbook is deliberately vendor neutral. Everything above can be done by hand.

What is hard by hand is the measurement: knowing which questions you lose, who wins them, what the engine says about them, and which third party pages carry those answers. [AnswerRank](https://answerrank.so) does that measurement and turns it into a ranked work list. See [what it is](../what-is-answerrank.md) and the [feature detail](https://answerrank.so/features).

---

Next: [AEO vs SEO](aeo-vs-seo.md) · Back to [documentation index](../README.md)
