# Hreflang Checker: Bulk Hreflang Tag & Return Link Validation

Paste a list of pages and get, for each one, its **hreflang annotations**, a **list of problems**, and the **alternate pages checked for real**: do they answer 200, do they redirect, and do they **link back** (Google ignores an hreflang pair that is not confirmed both ways). It reads only the public HTML and HTTP headers, like a search engine crawler.

- **Both sources**: `<link rel="alternate" hreflang="..." href="...">` tags in the HTML and `Link:` HTTP headers (used for PDFs and other non-HTML files).
- **Code validation** against the format Google documents (ISO 639-1 language, optional script, optional ISO 3166-1 alpha-2 region, or `x-default`): flags `en_US` (underscore), `en-UK` (the code is `GB`), a country alone (`us`, `de`... read as a language), unknown languages or regions, deprecated codes (`iw`, `in`, `ji`), extra subtags.
- **Page-level mistakes**: no self-referencing entry, no `x-default`, relative `href` (Google requires fully qualified URLs), the same code pointing to two different URLs, empty `href`, a canonical pointing to another URL, a `noindex` page (meta robots or `X-Robots-Tag`).
- **Alternates** (optional, on by default, up to 200 per page): HTTP status, redirect to another URL, missing return link, canonical on another URL, `noindex`, and a page that calls itself by another code than the one it is given.
- Errors are reported per page, they never stop the run.
- **Safe by design**: hosts that resolve to private, local or link-local addresses are refused (also after a redirect). Pages are read up to 2 MB.
- **Free during launch**: no per-page fee at the moment, you only pay Apify platform usage (covered by the Free plan's monthly credit for normal use).

## Input example

```json
{
  "urls": ["https://www.apple.com/fr/", "https://www.airbnb.com/"],
  "checkAlternates": true,
  "maxAlternates": 50
}
```

A bare domain is checked over HTTPS. Duplicates are checked once. Set `checkAlternates` to `false` to validate only the page's own annotations (one request per page).

## Example output

`https://www.airbnb.com/` (real run on 2026-12-02 with `maxAlternates: 3`, list of 96 entries shortened):
```json
{
  "url": "https://www.airbnb.com/",
  "status": 200,
  "finalUrl": "https://www.airbnb.com/",
  "canonical": "https://www.airbnb.com/",
  "hreflang": [
    {"hreflang": "en", "href": "https://www.airbnb.com/"},
    {"hreflang": "es-US", "href": "https://es.airbnb.com/"},
    {"hreflang": "zh-US", "href": "https://zh.airbnb.com/"},
    {"hreflang": "de", "href": "https://www.airbnb.de/"}
  ],
  "alternates": [
    {"href": "https://es.airbnb.com/", "status": 200, "finalUrl": "https://es.airbnb.com/", "returnLink": true, "error": null},
    {"href": "https://zh.airbnb.com/", "status": 200, "finalUrl": "https://zh.airbnb.com/", "returnLink": true, "error": null},
    {"href": "https://www.airbnb.de/", "status": 200, "finalUrl": "https://www.airbnb.de/", "returnLink": true, "error": null}
  ],
  "problems": [
    "no x-default: recommended for visitors whose language matches no version",
    "94 alternates: only the first 3 were checked",
    "alternate https://zh.airbnb.com/ is noindex",
    "alternate https://es.airbnb.com/ has its canonical on another URL (https://www.airbnb.mx/)"
  ],
  "error": null
}
```

`https://www.apple.com/fr/` (same run) lists 138 hreflang entries over 106 URLs; the 3 alternates checked answer 200 with a return link, and the only problem reported is the missing `x-default`. A page without annotations (e.g. `https://example.com`) returns `no hreflang annotations found`.

## Pricing

**Free during launch**: no per-page fee, only Apify platform usage. A price per checked page may be introduced later, with advance notice.

## Limits

- It reads the **HTML the server sends**, without running JavaScript: hreflang tags injected by JavaScript are not seen.
- It does **not read hreflang declared in XML sitemaps** (`xhtml:link`). Check one page per language template rather than a whole site.
- The code check follows Google's documented format. Region codes such as `es-419` (Latin America) are valid BCP 47 but are reported, because Google documents only two-letter ISO 3166-1 regions.
- URL comparison ignores the case of the scheme and host, the default port and the `#fragment`, but not the trailing slash: `/fr` and `/fr/` are different URLs, as they are for Google.
- Only `x-default` being absent is a recommendation; the other problems are reasons for Google to ignore some annotations. It does not tell you which version Google actually shows in a given country.
- Sites that block automated clients (Cloudflare challenge, 403) are reported with their HTTP status.
- It sends normal GET requests with a clear User-Agent. Only check pages you are allowed to look at.
