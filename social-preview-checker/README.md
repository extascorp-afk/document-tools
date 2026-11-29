# Social Preview Checker: Bulk Open Graph & Twitter Card Validation

Paste a list of pages and get, for each one, the **tags that build its link preview** on Facebook, LinkedIn, X, Slack, Discord or WhatsApp, a **list of problems**, and the **share image checked for real** (status, type, width x height). It reads only the public HTML of the page and its share image, like any link-preview bot.

- **Open Graph**: `og:title`, `og:type`, `og:image`, `og:url` (the four required by ogp.me) and `og:description`; missing ones are reported, all `og:*` tags are returned.
- **Twitter / X Card**: missing `twitter:card` (X then shows at most a small summary), invalid card type; all `twitter:*` tags are returned.
- **Page basics**: `<title>`, meta description, canonical URL. `og:url` different from the canonical URL is flagged (shares and likes get split between two URLs).
- **Mistakes that silently break previews**: duplicate `og:title` / `og:description` / `og:url` / `twitter:card` tags, a relative share-image URL or `og:url` (Open Graph requires absolute URLs), a page that returns 4xx/5xx or is not HTML.
- **The share image itself** (`og:image`, else `twitter:image`): HTTP status, content type, size in bytes, format and dimensions read from the file header (PNG, JPEG, GIF, WebP). Flags images under 200x200 (Facebook's minimum), under 1200x630 (recommended for large previews), a ratio far from 1.91:1 (cropped), and files over 8 MB (refused by Facebook).
- Errors are reported per page, they never stop the run.
- **Safe by design**: hosts that resolve to private, local or link-local addresses are refused (also after a redirect). Pages are read up to 2 MB, images only for their first 64 KB.
- **Free during launch**: no per-page fee at the moment, you only pay Apify platform usage (covered by the Free plan's monthly credit for normal use).

## Input example

```json
{
  "urls": ["https://github.com", "https://example.com", "https://www.python.org"]
}
```

A bare domain is checked over HTTPS. Duplicates are checked once.

## Example output

`https://www.python.org` (real run, tags shortened):
```json
{
  "url": "https://www.python.org",
  "status": 200,
  "og": {"title": "Welcome to Python.org", "image": "https://www.python.org/static/opengraph-icon-200x200.png", "...": "..."},
  "twitter": {},
  "image": {"url": "https://www.python.org/static/opengraph-icon-200x200.png", "status": 200, "contentType": "image/png",
            "bytes": 7821, "format": "png", "width": 200, "height": 200},
  "problems": [
    "missing twitter:card: X shows at most a small summary card",
    "share image is 200x200: 1200x630 or larger is recommended for large previews",
    "share image ratio 1.00:1 will be cropped in large previews (about 1.91:1 expected)"
  ],
  "error": null
}
```

`https://github.com` (real run) returns a 1200x630 JPEG share image and no problems. `https://example.com` (real run) returns `missing og:title`, `missing og:type`, `missing og:image`, `missing og:url`, `missing og:description`, `missing meta description` and `missing twitter:card`.

Each result also has `finalUrl` (after redirects), `title`, `description`, `canonical` and the full `og` / `twitter` tag maps.

## Pricing

**Free during launch**: no per-page fee, only Apify platform usage. A price per checked page may be introduced later, with advance notice.

## Limits

- It reads the **HTML the server sends**, without running JavaScript. Tags injected by JavaScript are not seen (most preview bots do not see them either).
- It does not show the preview exactly as each network renders it, and it cannot refresh a network's cache (use the Facebook Sharing Debugger or LinkedIn Post Inspector for that after a fix).
- Only the first `og:image` is checked. Image dimensions come from the file header: an unusual JPEG whose header is beyond the first 64 KB is reported as "not recognised". AVIF and SVG are not measured.
- The size thresholds are the platforms' published guidelines; networks change them from time to time.
- Sites that block automated clients (Cloudflare challenge, 403) are reported with their HTTP status.
- It sends normal GET requests with a clear User-Agent. Only check pages you are allowed to look at.
