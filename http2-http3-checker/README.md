# HTTP/2 & HTTP/3 Checker: Bulk QUIC, Alt-Svc & Compression Test

Paste a list of sites and get, for each one, **which HTTP versions it really offers** and **which compressions it sends**. Online testers check one site at a time; this checks hundreds in one run and returns JSON, CSV or Excel.

- **HTTP/2**: a real TLS handshake offering `h2` and `http/1.1` (ALPN), which is how browsers choose. You get the protocol the server picks and the TLS version.
- **HTTP/3, four separate facts**, because each one can be wrong on its own:
  - the **`Alt-Svc` header** (`h3=":443"; ma=86400`), parsed: protocol, port, max age;
  - the **HTTPS DNS record** (type 65, `alpn=h3`), which lets browsers start in HTTP/3 on the very first visit;
  - a **real HTTP/3 handshake on UDP**: a complete QUIC connection offering `h3`, as a browser opens it. It tells you whether UDP actually gets through, which the header cannot;
  - a **QUIC version probe**: one packet that servers normally answer with the list of versions they speak (QUIC v1, v2, drafts). Some CDNs never answer it although their HTTP/3 works, so it is information only.
- `http3: true` only when HTTP/3 is advertised **and** the handshake succeeds.
- Typical findings: HTTP/3 advertised but UDP blocked by a firewall; a QUIC endpoint that nothing advertises; `Alt-Svc` with draft versions only or a max age under one hour; HTTP/3 by `Alt-Svc` only (first visit stays in HTTP/2).
- **Compression**: the page is requested three times, accepting only `gzip`, only `br` (Brotli), only `zstd` (Zstandard), and the `Content-Encoding` of each answer is reported.
- Redirects are followed first: `example.com` → `www.example.com` is tested on the final host, the one visitors reach.
- Errors are reported per URL, they never stop the run.
- **Safe by design**: hosts that resolve to private, local or link-local addresses are refused, also after a redirect. Page bodies are not downloaded.
- **Cheap**: $0.30 per 1,000 URLs checked, pay per result.

## Input example

```json
{
  "urls": ["cloudflare.com", "github.com", "nginx.org"]
}
```

A bare domain is checked over HTTPS. Duplicates are checked once.

## Example output

Real run on Apify on 2026-12-17 (10 URLs, 10 s):
```json
{
  "url": "https://cloudflare.com",
  "finalUrl": "https://www.cloudflare.com/",
  "host": "www.cloudflare.com",
  "ip": "104.16.123.96",
  "status": 200,
  "http2": true,
  "http3": true,
  "http3Advertised": true,
  "tlsVersion": "TLSv1.3",
  "alpn": "h2",
  "certificateValid": true,
  "altSvcHeader": "h3=\":443\"; ma=86400",
  "altSvc": [{"protocol": "h3", "host": "", "port": 443, "maxAge": 86400}],
  "dnsHttpsAlpn": ["h3", "h2"],
  "quicTested": true,
  "quicPort": 443,
  "quicVersions": ["QUIC v1"],
  "http3Handshake": true,
  "compression": {"gzip": true, "br": true, "zstd": false},
  "contentType": "text/html",
  "compressible": true,
  "problems": [],
  "warnings": [],
  "error": null
}
```

In the same run, `nginx.org` answered:
```json
{
  "http2": false,
  "http3": false,
  "tlsVersion": "TLSv1.2",
  "alpn": "http/1.1",
  "compression": {"gzip": true, "br": false, "zstd": false},
  "problems": ["HTTP/2 is not offered: the server picks HTTP/1.1 (one request at a time per connection, no header compression)"],
  "warnings": ["HTTP/3 is not offered", "only gzip was offered to our client: Brotli or Zstandard give smaller text files"]
}
```

`github.com` and `www.wikipedia.org` offered HTTP/2 without HTTP/3 (no `Alt-Svc`, no HTTPS record, no QUIC answer); `www.bing.com` and `www.airbnb.com` ignored the version probe but completed the handshake (`http3: true`, `quicVersions: null`); `www.booking.com` answered the version probe, but advertises no HTTP/3 and refused the handshake; `127.0.0.1` was refused.

| Field | Meaning |
|---|---|
| `host`, `ip` | the final host after redirects and the address tested |
| `http2` | the server picks `h2` in the TLS handshake |
| `http3Advertised` | `h3` is in the `Alt-Svc` header or in the HTTPS DNS record |
| `http3` | advertised **and** the HTTP/3 handshake succeeded |
| `http3Handshake` | a complete QUIC handshake with `h3` succeeded on UDP |
| `tlsVersion`, `alpn` | what the handshake negotiated |
| `certificateValid` | `false`: the handshake only worked without verifying the certificate |
| `altSvc` | parsed `Alt-Svc` entries: `{protocol, host, port, maxAge}` |
| `dnsHttpsAlpn` | `alpn` of the HTTPS DNS record; `[]` no record; `null` lookup failed |
| `quicVersions` | versions listed by the server in answer to the version probe; `null` no answer (which does not mean HTTP/3 is off) |
| `compression` | `{gzip, br, zstd}`: `true` if the answer came back in that encoding; `null` test failed |
| `problems` | what costs speed for every visitor |
| `warnings` | what to look at |

## Pricing

**$0.0003 per URL checked** ($0.30 per 1,000 URLs), pay per event. Every URL you submit produces one result and counts as one URL, including URLs that return an error. Apify's Free plan includes monthly credit that covers small runs.

## Limits

- The HTTP/3 test is a **complete QUIC handshake** in which the server accepts `h3`. No page is requested over HTTP/3, so a server that accepts the connection and then fails to answer requests is not detected. A real browser visit (DevTools, Protocol column) stays the reference.
- Everything is measured **from Apify's servers, over IPv4**: a firewall can drop UDP for some visitors and not for us, or the reverse. A failed handshake on a site that advertises HTTP/3 is reported as a warning, not as a failure.
- **Compression depends on the client**: some sites send Brotli or Zstandard only to browsers they recognise, or only for large files. We announce ourselves with a clear User-Agent, so `br: false` means "not sent to us". Only the page itself is tested, not its CSS, JavaScript or images.
- The HTTPS DNS record is read through Google Public DNS (DNS over HTTPS). If that lookup fails, the field is `null` and nothing is concluded from it.
- Only the first address of the host is tested; a site behind several CDNs or regions can answer differently elsewhere.
- Sites reachable only over IPv6, or only over plain http://, are reported with an error or a problem, not tested.
- It does not grade TLS ciphers or certificates in depth: see our [SSL Certificate Checker](https://apify.com/extas_corp/ssl-certificate-checker).
- It sends a few normal GET requests and a few small UDP packets per site. Only check sites you are allowed to look at.
