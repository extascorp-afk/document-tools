# Structured Data Validator: Bulk JSON-LD & Schema Markup Check

Paste a list of pages and get, for each one, the **schema.org types found in its JSON-LD**, a list of **problems** (things that stop a rich result) and a list of **warnings** (recommended properties that are missing). The rules are the required and recommended properties that Google Search Central documents for each rich result. It reads only the public HTML, like a search engine crawler, and checks hundreds of pages in one run, where the online testers take one URL at a time.

- **Broken markup**: a JSON-LD block that is not valid JSON (trailing comma, raw line break in a string, HTML left inside...) with the parser's line and column, an empty block, a missing `@context`, a top-level object without `@type`.
- **Required properties** (reported as problems) and **recommended properties** (reported as warnings) for:
  - `Product`: `name`, and one of `review`, `aggregateRating`, `offers`; each offer needs `price` (or `priceSpecification.price`), an `AggregateOffer` needs `lowPrice` and `priceCurrency`
  - `Article`, `NewsArticle`, `BlogPosting`: no required property; `author`, `author.name`, `datePublished`, `dateModified`, `headline`, `image` recommended
  - `BreadcrumbList`: `itemListElement`, and for each item `position`, `name`, and `item` (except the last one)
  - `Event` and its common subtypes: `name`, `startDate`, `location`, `location.address` (not asked of a `VirtualLocation`)
  - `JobPosting`: `title`, `description`, `datePosted`, `hiringOrganization`, and `jobLocation` or `applicantLocationRequirements`
  - `Recipe`: `name`, `image`
  - `VideoObject`: `name`, `thumbnailUrl`, `uploadDate`
  - `LocalBusiness` and its common subtypes (`Restaurant`, `Store`, `Dentist`, `Hotel`...): `name`, `address`
  - `Review`: `author`, `reviewRating.ratingValue`; `AggregateRating`: `ratingValue`, and `ratingCount` or `reviewCount`; both need `itemReviewed` when they are not nested in the item they rate
- **Dates** (`datePublished`, `startDate`, `uploadDate`, `datePosted`...) that are not in ISO 8601 format.
- **Everything is visited**: several blocks per page, `@graph`, lists, and objects nested at any depth (a `Product` inside a `WebPage`, an `AggregateRating` inside a `Recipe`).
- `FAQPage` gets a warning: Google no longer shows the FAQ rich result (see [Google's FAQ documentation page](https://developers.google.com/search/docs/appearance/structured-data/faqpage)).
- Errors are reported per page, they never stop the run.
- **Safe by design**: hosts that resolve to private, local or link-local addresses are refused (also after a redirect). Pages are read up to 5 MB.
- **Cheap**: $0.30 per 1,000 pages checked, pay per result.

## Input example

```json
{
  "urls": [
    "https://www.bbcgoodfood.com/recipes/classic-lasagne",
    "https://wordpress.org/plugins/wordpress-seo/",
    "https://www.ikea.com/us/en/cat/billy-bookcases-58288/"
  ]
}
```

A bare domain is checked over HTTPS. Duplicates are checked once.

## Example output

Real run on 2026-12-07:
```json
{
  "url": "https://wordpress.org/plugins/wordpress-seo/",
  "status": 200,
  "finalUrl": "https://wordpress.org/plugins/wordpress-seo/",
  "jsonLdBlocks": 1,
  "types": ["SoftwareApplication", "Product", "AggregateRating", "InteractionCounter", "Offer", "Organization"],
  "checkedTypes": ["AggregateRating", "Product"],
  "microdataTypes": [],
  "problems": [],
  "warnings": ["Product: offers is missing recommended property availability"],
  "error": null
}
```

In the same run, the bbcgoodfood.com recipe has 3 blocks, 3 types checked (`AggregateRating`, `BreadcrumbList`, `Recipe`), no problem and two warnings (`Recipe: missing recommended property aggregateRating`, `Recipe: missing recommended property video`; its rating sits in a separate block, see Limits). The IKEA category page has 2 blocks, `AggregateRating`, `BreadcrumbList` and `Product` checked, and the same `availability` warning. `https://www.python.org/` has a `WebSite` block that needs no check. A page without markup (e.g. `https://example.com`) returns `no structured data found in the HTML`.

A page with mistakes returns problems such as:
```
JSON-LD block 1 is not valid JSON (Illegal trailing comma before end of object: line 1 column 67 (char 66)): search engines ignore the whole block
Product: missing required property name
Product: offers is missing required property price or priceSpecification.price
BreadcrumbList: item 2 is missing required property item (only the last one may omit it)
VideoObject: missing required property uploadDate
```

| Field | Meaning |
|---|---|
| `types` | every schema.org `@type` found in the JSON-LD, at any depth |
| `checkedTypes` | the types that were compared with Google's requirements |
| `microdataTypes` | types declared with Microdata (`itemtype`): listed, not validated |
| `problems` | invalid JSON, missing `@context` / `@type`, missing required properties |
| `warnings` | missing recommended properties, non ISO 8601 dates, notes |

## Pricing

**$0.0003 per page checked** ($0.30 per 1,000 pages), pay per event. Every URL you submit produces one result and counts as one page, including pages that return an error. Apify's Free plan includes monthly credit that covers small runs.

## Limits

- It reads the **HTML the server sends**, without running JavaScript: JSON-LD injected by JavaScript (some tag managers and single-page apps) is not seen. If this tool finds nothing where Google's Rich Results Test finds markup, that is the reason.
- It validates **JSON-LD only**. Microdata types are listed; Microdata and RDFa properties are not checked.
- It checks the **presence** of properties, the JSON syntax and the date format. It does not check that values are true, that they match the visible page, or Google's content policies; a page without problems here is not guaranteed a rich result.
- Objects split across several blocks and linked by `@id` are **not merged**: a `Recipe` whose `aggregateRating` is declared in another block gets a "missing recommended property" warning.
- Only the types listed above are checked. Other types (`Organization`, `WebSite`, `SoftwareApplication`, `Course`, `HowTo`...) are listed in `types` without checks. Subtypes outside the common ones (for example a rare `LocalBusiness` subtype) are not recognised.
- The rules were read from Google Search Central's documentation on 2026-12-07. Google changes them from time to time; conditional rules (for example `jobLocationType` for fully remote jobs) are not covered.
- Sites that block automated clients (Cloudflare challenge, 403) are reported with their HTTP status.
- It sends normal GET requests with a clear User-Agent. Only check pages you are allowed to look at.
