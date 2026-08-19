# Schema and structured data

Structured data tells a machine what a page is about in a format it does not have to infer. For answer engines it is a supporting signal rather than a magic switch, and it is cheap enough to be worth doing properly.

## What to expect from it

Schema does not make an engine recommend you. It makes your facts unambiguous, which helps in three specific ways: entity resolution, eligibility for rich results in classic search, and cleaner extraction of the fields you care about.

Treat it as removing doubt, not as adding persuasion.

## The types worth your time

| Type | Use it for | Notes |
|---|---|---|
| **Organization** | Your business identity | Name, URL, logo, sameAs links to your real profiles |
| **WebSite** | Site level identity | Include your name so it can be attributed |
| **Product** | Physical or digital products | Include price, availability, and real review data only |
| **Service** | Service businesses | Pair with areaServed for local |
| **LocalBusiness** | Anything with a location | Must match your Business Profile exactly |
| **FAQPage** | Genuine question and answer blocks | Only when the Q and A are visible on the page |
| **HowTo** | Real step by step processes | Steps must exist in the visible content |
| **Article** | Editorial content | Include a real author with a real identity |
| **BreadcrumbList** | Site hierarchy | Cheap and helps machines understand structure |

## Rules that keep you out of trouble

**Mark up what is visible.** Schema describing content a user cannot see is a policy violation in classic search and it is dishonest signalling for answer engines.

**Never invent review data.** Aggregate ratings that do not come from real, visible reviews are the single most abused schema type. It is checkable, and being caught is worse than having no markup.

**Do not ship two competing graphs.** If your SEO plugin already outputs Article or Organization markup, do not add a second copy from another tool. Conflicting graphs produce unpredictable results. The [Auto AEO plugin](../integrations/wordpress-plugin.md) suppresses its own Article markup when a major SEO plugin is active, for exactly this reason.

**Keep it in sync.** Schema that says one price and a page that says another is worse than no schema, because it introduces contradiction where you were trying to remove it.

**Use sameAs honestly.** Link to profiles you actually control. This is one of the clearest ways to tell a machine that the YouTube channel, the marketplace storefront, and the website are one business.

## A minimal, high value setup

For most sites, this covers the ground:

1. Organization plus WebSite on every page, with sameAs pointing at your real profiles
2. Product or Service on the pages that sell
3. LocalBusiness on the contact or location page, matching your Business Profile exactly
4. FAQPage on pages with genuine FAQ blocks
5. BreadcrumbList site wide
6. Article with a real author on editorial content

Validate with Google's Rich Results Test and Schema.org's validator. Both catch the common mistakes in seconds.

## What schema will not fix

If your content does not answer the question, no markup rescues it. Structured data is a description of your content, and a precise description of a weak page is still a weak page.

---

Next: [llms.txt, robots, and AI crawlers](llms-txt-and-crawlers.md) · Back to [documentation index](../README.md)
