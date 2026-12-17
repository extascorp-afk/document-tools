# Document tools and public-data scrapers for AI pipelines

Hosted, pay-per-use tools that turn documents and public web data into clean, LLM-ready output. Nothing to install: call them from the Apify console, the API, Python, JavaScript, Make, Zapier or n8n.

Try the converters free in your browser at **[hackthehydra.com](https://hackthehydra.com)**. Full list of robots: [hackthehydra.com/apify-robots](https://hackthehydra.com/apify-robots/).

## Document converters

| Tool | What it does | Run it |
| --- | --- | --- |
| [`pdf-to-markdown`](pdf-to-markdown) | PDF → Markdown with headings, tables, OCR for scanned pages | [apify.com/extas_corp/pdf-to-markdown](https://apify.com/extas_corp/pdf-to-markdown) |
| [`image-ocr`](image-ocr) | Bulk image → text (Tesseract), confidence + word boxes | [apify.com/extas_corp/image-ocr](https://apify.com/extas_corp/image-ocr) |
| [`document-to-markdown`](document-to-markdown) | DOCX, PPTX, XLSX, HTML, EPUB → Markdown | [apify.com/extas_corp/document-to-markdown](https://apify.com/extas_corp/document-to-markdown) |
| [`website-to-markdown`](website-to-markdown) | Crawl a site (sitemap, depth, globs, robots.txt) → clean Markdown per page for RAG | [apify.com/extas_corp/website-to-markdown](https://apify.com/extas_corp/website-to-markdown) |

## Data scrapers (public data, no login, no proxy)

| Tool | What it does | Run it |
| --- | --- | --- |
| [`google-play-reviews-scraper`](google-play-reviews-scraper) | Google Play reviews by app ID/URL, country, language, stars, date, developer replies | [apify.com/extas_corp/google-play-reviews-scraper](https://apify.com/extas_corp/google-play-reviews-scraper) |
| [`appstore-reviews-scraper`](appstore-reviews-scraper) | Apple App Store reviews by app ID and country | [apify.com/extas_corp/appstore-reviews-scraper](https://apify.com/extas_corp/appstore-reviews-scraper) |
| [`hackernews-scraper`](hackernews-scraper) | Hacker News stories, comments and "Who is hiring" threads | [apify.com/extas_corp/hackernews-scraper](https://apify.com/extas_corp/hackernews-scraper) |
| [`bluesky-scraper`](bluesky-scraper) | Bluesky posts and profiles via the public API | [apify.com/extas_corp/bluesky-scraper](https://apify.com/extas_corp/bluesky-scraper) |
| [`wayback-machine-scraper`](wayback-machine-scraper) | Wayback Machine snapshots / archived URL list for a domain | [apify.com/extas_corp/wayback-machine-scraper](https://apify.com/extas_corp/wayback-machine-scraper) |
| [`redirect-checker`](redirect-checker) | Follow every redirect hop of a list of URLs and report the chain and final status | [apify.com/extas_corp/redirect-checker](https://apify.com/extas_corp/redirect-checker) |
| [`ssl-certificate-checker`](ssl-certificate-checker) | Check SSL/TLS certificates in bulk: expiry date, issuer, alternative names, trust and hostname errors | [apify.com/extas_corp/ssl-certificate-checker](https://apify.com/extas_corp/ssl-certificate-checker) |
| [`email-auth-checker`](email-auth-checker) | Audit SPF, DKIM, DMARC, MTA-STS, TLS-RPT and BIMI of many domains from public DNS: score, grade and issues | [apify.com/extas_corp/email-auth-checker](https://apify.com/extas_corp/email-auth-checker) |
| [`domain-availability-checker`](domain-availability-checker) | Check domains in bulk through official RDAP: available or registered, expiry date and days left, registrar, status, nameservers | [apify.com/extas_corp/domain-availability-checker](https://apify.com/extas_corp/domain-availability-checker) |
| [`security-headers-checker`](security-headers-checker) | Grade HTTP security headers (HSTS, CSP, clickjacking, cookies, version leaks) A to F and check security.txt, in bulk | [apify.com/extas_corp/security-headers-checker](https://apify.com/extas_corp/security-headers-checker) |
| [`robots-sitemap-checker`](robots-sitemap-checker) | Validate robots.txt and the XML sitemaps it declares (blocked site, broken Sitemap lines, 50k limit, bad lastmod, duplicates, dead URLs), in bulk | [apify.com/extas_corp/robots-sitemap-checker](https://apify.com/extas_corp/robots-sitemap-checker) |
| [`social-preview-checker`](social-preview-checker) | Check Open Graph and Twitter Card tags of many pages (missing or duplicate tags, og:url vs canonical) and test the share image (status, type, dimensions, ratio, 8 MB limit) | [apify.com/extas_corp/social-preview-checker](https://apify.com/extas_corp/social-preview-checker) |
| [`hreflang-checker`](hreflang-checker) | Validate hreflang tags of many pages (codes, self-reference, x-default, canonical conflicts) and check every alternate for status, redirects and return links | [apify.com/extas_corp/hreflang-checker](https://apify.com/extas_corp/hreflang-checker) |
| [`structured-data-validator`](structured-data-validator) | Check the JSON-LD structured data of many pages: invalid JSON, missing required and recommended properties for Google rich results (Product, Article, Breadcrumb, Event, JobPosting, Recipe, Video, LocalBusiness, reviews) | [apify.com/extas_corp/structured-data-validator](https://apify.com/extas_corp/structured-data-validator) |
| [`mixed-content-checker`](mixed-content-checker) | Find the http:// scripts, stylesheets, iframes, images, forms and links left on many HTTPS pages, sorted by what browsers do with them (blocked or auto-upgraded), and test whether each resource works over https:// | [apify.com/extas_corp/mixed-content-checker](https://apify.com/extas_corp/mixed-content-checker) |
| [`http2-http3-checker`](http2-http3-checker) | Check which HTTP versions many sites really offer: HTTP/2 by TLS handshake (ALPN), HTTP/3 by Alt-Svc header, HTTPS DNS record and a real QUIC handshake on UDP, plus gzip, Brotli and Zstandard compression | [apify.com/extas_corp/http2-http3-checker](https://apify.com/extas_corp/http2-http3-checker) |

Each folder holds the documentation of one tool: inputs, output fields, examples and FAQ.

## Call a tool from the command line

```bash
curl -X POST "https://api.apify.com/v2/acts/extas_corp~pdf-to-markdown/run-sync-get-dataset-items?token=$APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"pdfUrls":[{"url":"https://arxiv.org/pdf/1706.03762"}]}'
```

## Call a tool from Python

```python
from apify_client import ApifyClient  # pip install apify-client

client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("extas_corp/pdf-to-markdown").call(
    run_input={"pdfUrls": [{"url": "https://arxiv.org/pdf/1706.03762"}]}
)
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["markdown"][:500])
```

A free Apify account includes monthly credits, enough to try every tool.

## Questions and requests

Open an issue here to report a problem or ask for a new input option or a new tool.

This repository contains documentation and usage examples only.
