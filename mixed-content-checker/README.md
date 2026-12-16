# Mixed Content Checker: Bulk HTTP Resources on HTTPS Pages

Paste a list of HTTPS pages and get, for each one, every **http:// resource, form and internal link** it still references, sorted by what browsers do with them, and whether each resource **works over https://**. It reads the public HTML like a crawler and checks hundreds of pages in one run, where the browser console shows one page at a time.

- **Blocked by browsers** (the page can break): `<script src>`, stylesheets and `@import`, `<iframe>`, `<frame>`, `<object>`, `<embed>`, `<track>`, `<link rel=preload|modulepreload|manifest>`.
- **Auto-upgraded by browsers** (they request https:// instead; the resource breaks if its https:// version does not exist): `<img src|srcset>`, `<picture><source>`, `<audio>`, `<video src|poster>`.
- **Other http:// references**: icons and other `<link>` tags, `url()` in `<style>` blocks and `style` attributes.
- **Forms** whose `action` or `formaction` is http://: browsers warn before sending and the data travels unencrypted.
- **`<base href="http://...">`**, which turns every relative URL of the page into http://.
- **Links to the site's own http:// URLs** (each one costs a redirect).
- **Inside external files too**: http:// `url()` and `@import` in the page's style sheets, and http:// URLs written in the site's own JavaScript (inline or in files), the usual place for them on single-page apps. Each file is read once per run, even when many pages share it.
- **https:// test**: for each insecure resource, the https:// URL is requested. `httpsAvailable: true` means replacing `http://` by `https://` is enough; `false` means the resource fails over HTTPS (host it yourself or remove it).
- Reads the page's **`upgrade-insecure-requests`** policy (CSP header or `<meta>`) and adjusts the verdict.
- Errors are reported per page, they never stop the run.
- **Safe by design**: hosts that resolve to private, local or link-local addresses are refused (also after a redirect and for the https:// tests). Pages are read up to 5 MB.
- **Cheap**: $0.30 per 1,000 pages checked, pay per result.

## Input example

```json
{
  "urls": [
    "https://very.badssl.com/",
    "https://mixed-form.badssl.com/",
    "https://www.python.org/"
  ],
  "checkHttpsVersion": true,
  "maxHttpsChecks": 30,
  "readCssAndJsFiles": true,
  "maxFilesPerPage": 20
}
```

A bare domain is checked over HTTPS. Duplicates are checked once.

## Example output

Real run on Apify on 2026-12-11 ([badssl.com](https://badssl.com/) publishes test pages with deliberate mistakes):
```json
{
  "url": "https://very.badssl.com/",
  "status": 200,
  "finalUrl": "https://very.badssl.com/",
  "insecureCount": 3,
  "upgradeInsecureRequests": false,
  "blocked": [
    {"tag": "script", "attr": "src", "url": "http://http.badssl.com/test/imported.js",
     "httpsAvailable": false, "httpsStatus": "redirects back to http://http.badssl.com/test/imported.js"}
  ],
  "autoUpgraded": [
    {"tag": "img", "attr": "src", "url": "http://very.badssl.com/image.jpg", "httpsAvailable": true, "httpsStatus": 200}
  ],
  "other": [],
  "insecureForms": [
    {"tag": "form", "attr": "action", "url": "http://http.badssl.com/resources/form-submitted.html"}
  ],
  "insecureInternalLinks": ["http://very.badssl.com/image.jpg"],
  "problems": [
    "1 script/style/frame/object resource(s) over http://: browsers block them, the page may break",
    "http://http.badssl.com/test/imported.js has no working https:// version (redirects back to http://http.badssl.com/test/imported.js): switching to https:// will not work: host it yourself or remove it",
    "1 form(s) submit to http://: browsers warn before sending, the data travels unencrypted"
  ],
  "warnings": [
    "1 image/audio/video URL(s) over http://: browsers upgrade them to https, write them as https://",
    "1 link(s) to this site's own http:// URLs (each costs a redirect)"
  ],
  "error": null
}
```

In the same run (7 pages, 10.5 s), `https://mixed.badssl.com/` had one http:// image whose https:// version answers 200 (a warning only), `https://mixed-form.badssl.com/` one form posting to http://, `https://www.python.org/` and `https://example.com` nothing, and `http://neverssl.com` was reported as served over plain http://. When a server resets the connection during a test, the resource is marked `"httpsAvailable": null` with `not tested: ...` and a warning asks to run the page again, rather than reporting a false failure.

Reading external files was added on 2026-12-16 (the result above predates it, so it lacks the two fields `httpUrlsInScripts` and `filesRead`). In a run that day, `https://www.php.net/` had 13 files read and one hit. It is a keyboard easter egg that sends the visitor to another site, not a fault, which is why these URLs are only a warning:

```json
"httpUrlsInScripts": [{"url": "http://python.org", "file": "https://www.php.net/cached.php?t=1796812803&f=/js/common.js"}]
```

| Field | Meaning |
|---|---|
| `insecureCount` | http:// resources plus http:// forms |
| `upgradeInsecureRequests` | the page asks browsers to upgrade every request (CSP) |
| `blocked` | resources browsers block: `{tag, attr, url, httpsAvailable, httpsStatus}` |
| `autoUpgraded` | images, audio, video that browsers upgrade to https:// |
| `other` | icons, `<link>` tags, CSS `url()`; `file` gives the style sheet when the reference comes from an external one |
| `insecureForms` | forms that submit to http:// |
| `insecureInternalLinks` | `<a href>` to the site's own http:// URLs |
| `httpUrlsInScripts` | http:// URLs written as strings in JavaScript: `{url, file}`. A hint, not a verdict: the script may request them, or only use them as a link |
| `filesRead` | number of external CSS and JS files read |
| `problems` | what breaks or exposes data |
| `warnings` | what to clean up |

## Pricing

**$0.0003 per page checked** ($0.30 per 1,000 pages), pay per event. Every URL you submit produces one result and counts as one page, including pages that return an error. The https:// tests and the CSS/JS files are included. Apify's Free plan includes monthly credit that covers small runs.

## Limits

- It reads the **HTML the server sends**, without running JavaScript: resources added by scripts (tag managers, ads, lazy loaders that set `src` later) are not seen. The browser console of a real visit stays the reference.
- External files: style sheets from any host, but only the **site's own** scripts (same host or a subdomain), 2 MB and 20 files per page by default. Third-party scripts, style sheets imported by another style sheet, and URLs assembled piece by piece in code are not seen. XML namespaces (`http://www.w3.org/...`), schema.org and localhost addresses are ignored.
- Browsers differ slightly: auto-upgrading images, audio and video is the behaviour of Chrome and Edge (since version 86) and Firefox (since version 127); other or older browsers may load them with a warning or block them.
- `httpsAvailable` is one request from Apify's servers: a resource can answer here and still fail for some visitors, or be blocked here by an anti-bot filter (the status is given).
- Pages served over plain http:// are reported as such: mixed content only exists on HTTPS pages.
- Sites that block automated clients (Cloudflare challenge, 403) are reported with their HTTP status.
- It sends normal GET (and HEAD for the https:// tests) requests with a clear User-Agent. Only check pages you are allowed to look at.
