# PHP RFC: HTTP QUERY Method (RFC 10008) Support

* **Version:** 0.1 (Draft)
* **Date:** 2026-11-28
* **Author:** [Your Name], `<your-email@example.com>`
* **Status:** Draft
* **Target Version:** PHP 8.7
* **First Published at:** `[https://wiki.php.net/rfc/http_query_method](https://wiki.php.net/rfc/http_query_method)`

---

## Introduction

On June 15, 2026, the IETF published **RFC 10008: The HTTP QUERY Method** as a Proposed Standard, registering `QUERY` in the IANA HTTP Method Registry. `QUERY` is a safe, idempotent, and cacheable HTTP method that carries a request body defining the query parameters—bridging the long-standing gap between `GET` (safe/cacheable, but URL-length-bound and lacking reliable body semantics) and `POST` (supports request bodies, but unsafe and uncacheable).

Adoption across the PHP ecosystem is already underway:

* **PHP 8.6.0** merged `php/php-src#22615`, updating the built-in CLI development server (`php -S`) so it accepts `QUERY` requests rather than returning `501 Not Implemented`.
* **Laravel** added `Http::query()` and testing helpers in 13.19, followed by `Route::query()` in 13.35.
* **Symfony 7.4** added `QUERY` support in HttpFoundation and `CachingHttpClient`.
* **Guzzle** merged RFC 10008 §2.5 redirect semantics (`guzzle/guzzle#3702`).
* **Swoole** merged coroutine engine support in 6.1.11 / 6.2.4.

While userland frameworks and HTTP clients have moved quickly, **PHP Core's native HTTP stream wrapper (`ext/standard/http_fopen_wrapper.c`) is not compliant with RFC 10008**, and PHP's SAPI-level expectations for `QUERY` request bodies remain undocumented and untested for edge cases.

This RFC proposes bringing PHP Core into compliance with RFC 10008 by updating the HTTP stream wrapper's redirect and `Content-Type` handling, formalizing SAPI and `request_parse_body()` behavior, and establishing clear boundaries between PHP Core and userland.

---

## Proposal

### 1. HTTP Stream Wrapper (`ext/standard/http_fopen_wrapper.c`)

PHP's built-in `http://` and `https://` stream wrapper is the only HTTP client implemented directly in `php-src`. To comply with RFC 10008, this RFC proposes two changes to `http_fopen_wrapper.c`:

#### 1.1 Redirect Semantics (RFC 10008 §2.5)

When `follow_location` is enabled (the default), redirects received in response to a `QUERY` request must be handled as follows:

| Status Code | Behavior for `QUERY` |
| --- | --- |
| **`301 Moved Permanently`** | Preserve the `QUERY` method and re-transmit the request body (`content`), `Content-Type`, and `Content-Length`. |
| **`302 Found`** | Preserve the `QUERY` method and re-transmit the request body (`content`), `Content-Type`, and `Content-Length`. |
| **`303 See Other`** | Switch the method to `GET`, drop the request body, and strip `Content-Type`, `Content-Length`, and `Transfer-Encoding` headers. |
| **`307 Temporary Redirect`** | Preserve the `QUERY` method and re-transmit the request body (`content`), `Content-Type`, and `Content-Length`. |
| **`308 Permanent Redirect`** | Preserve the `QUERY` method and re-transmit the request body (`content`), `Content-Type`, and `Content-Length`. |

**Rationale:** Unlike `POST`—which clients historically rewrite to `GET` on `301`/`302`—RFC 10008 §2.5 requires `QUERY` redirects to preserve the method and payload unless `303 See Other` is returned. Conversely, `303 See Other` is specifically designated by RFC 10008 §2.4 to redirect clients to a cacheable, `GET`-able result URI, requiring the method downgrade and body removal.

#### 1.2 `Content-Type` Validation and Body Transmission (RFC 10008 §2)

RFC 10008 requires that a `QUERY` request with a payload include a `Content-Type` header matching its content, and prohibits servers from content-sniffing to infer it.

When `stream_context_create()` is used with `'method' => 'QUERY'`:

1. If `'content'` is non-empty and no `Content-Type` header is provided in `'header'`, PHP **must not** silently inject `application/x-www-form-urlencoded` (as `QUERY` payloads are commonly `application/json`, `application/graphql`, or custom query media types). Instead, PHP will emit an `E_WARNING`:
> `HTTP QUERY request with a non-empty content body should specify a Content-Type header`


2. `Content-Length` will be automatically calculated and sent for `QUERY` requests with a body (including `Content-Length: 0` when an empty body is explicitly provided), unless `Transfer-Encoding` is manually specified.

---

### 2. SAPI Layer & Request Body Handling

#### 2.1 Built-in CLI Server (`sapi/cli/php_http_parser.c`)

PHP 8.6.0 already recognizes `QUERY` in `php -S` (`php/php-src#22615`). This RFC adds comprehensive `.phpt` test coverage verifying:

* `Transfer-Encoding: chunked` bodies on `QUERY` requests stream cleanly into `php://input`.
* `QUERY` requests with `Content-Length: 0` do not hang or error.
* `$_SERVER['REQUEST_METHOD']` is populated as `'QUERY'`.

#### 2.2 FPM, FastCGI, CGI, Apache2Handler, and Embed SAPIs

All standard SAPIs already pass `SG(request_info).request_method` (`'QUERY'`) through to `$_SERVER['REQUEST_METHOD']` and expose the raw request body via `php://input`. No breaking SAPI changes are required. Documentation will be updated to clarify that `post_max_size` applies to `request_parse_body()` calls on `QUERY` requests, while `php://input` reads the raw stream.

#### 2.3 Superglobals and `request_parse_body()`

This RFC explicitly **does not** populate `$_POST` for `QUERY` requests and **does not** introduce a new `$_QUERY` superglobal:

* **Why not `$_POST`:** Existing PHP applications and security middleware frequently assume `$_POST` indicates a state-mutating request. Populating `$_POST` for a safe, idempotent `QUERY` request introduces semantic ambiguity and potential CSRF/authorization bugs.
* **Why not `$_QUERY`:** PHP Internals avoids adding new superglobals. Furthermore, `QUERY` payloads are predominantly JSON, GraphQL, or custom DSLs rather than `application/x-www-form-urlencoded`, meaning a `$_QUERY` superglobal would be empty for most real-world APIs.
* **Recommended pattern:** Developers handling `application/x-www-form-urlencoded` or `multipart/form-data` `QUERY` bodies should use `request_parse_body()` (introduced in PHP 8.4), which already supports arbitrary HTTP methods and throws `RequestParseBodyException` when `Content-Type` is missing or unsupported. Developers handling JSON/GraphQL should continue reading `php://input` (or use framework request abstractions).

---

### 3. Explicit Non-Goals (Userland & Upstream Responsibilities)

To keep PHP Core focused and avoid overreach, the following are explicitly out of scope for this RFC:

* **Automatic `400` / `415` rejection in SAPIs:** SAPIs will not automatically reject `QUERY` requests missing a `Content-Type` header. Frameworks and APIs require control over error formatting (e.g., RFC 9457 Problem Details) and logging.
* **Response headers (`Accept-Query`, `Location`, `Content-Location`):** Already supported via `header()`.
* **Body-keyed HTTP caching (RFC 10008 §2.7):** PHP Core has no built-in HTTP cache; this belongs to reverse proxies, CDNs, and userland caching clients.
* **`ext/curl` `303` redirect behavior:** When `CURLOPT_FOLLOWLOCATION` is combined with `CURLOPT_CUSTOMREQUEST => 'QUERY'`, `libcurl` currently preserves `QUERY` even on `303 See Other`. Because `ext/curl` is a thin wrapper around `libcurl`, fixing this belongs upstream in `libcurl` rather than via a PHP-side workaround.

---

## Impact on the PHP Ecosystem

* **API Developers:** Gain standards-compliant `QUERY` support in PHP's native stream wrapper for lightweight HTTP calls and testing without requiring third-party clients, alongside clear, documented patterns (`php://input` and `request_parse_body()`) for server-side handling.
* **PHP Frameworks (Laravel, Symfony, Slim, API Platform):** Benefit from consistent behavior between `php -S` (local dev), FPM/Swoole (production), and native stream-based HTTP clients. Because `$_POST` is untouched, existing framework request-parsing and CSRF middleware remain unaffected.
* **Intermediaries & Deployment:** Developers adopting `QUERY` should note that while Envoy, Traefik 3.8+, and Cloudflare pass `QUERY` natively, NGINX (`nginx#1488`) and Apache httpd (`httpd#1059`) have pending PRs, and strict WAF rulesets (AWS WAF, OWASP CRS) may require explicitly allowlisting `QUERY`.

---

## Backward Incompatible Changes

1. **HTTP Stream Wrapper Redirects:** Code using `file_get_contents()` or `fopen()` with `'method' => 'QUERY'` and `follow_location => true` will now preserve `QUERY` and the request body on `301`/`302` redirects, and downgrade to `GET` without a body on `303`. Previously, `http_fopen_wrapper.c` did not handle `QUERY` redirect semantics according to RFC 10008.
2. **Missing `Content-Type` Warning:** Sending a `QUERY` request with a non-empty `'content'` via the HTTP stream wrapper without a `Content-Type` header will now emit an `E_WARNING`.

---

## Proposed PHP Version(s)

**PHP 8.7**

---

## RFC Impact

* **To SAPIs:** Adds test coverage for `cli-server` (`php -S`); no behavioral changes to FPM, CGI, Apache2Handler, or Embed.
* **To Existing Extensions:** Updates `ext/standard` (`http_fopen_wrapper.c`). No changes to `ext/curl`, `ext/session`, or `ext/filter`.
* **To Opcache:** None.
* **New Constants:** None.
* **php.ini Defaults:** None.

---

## Open Issues

1. Should the missing `Content-Type` check on `QUERY` in `http_fopen_wrapper.c` emit an `E_WARNING` (as proposed), or remain silent to match `POST`/`PUT` behavior in the stream wrapper?

---

## Unaffected PHP Functionality

* `$_GET`, `$_POST`, `$_REQUEST`, and `$_FILES` superglobals.
* `ext/curl` (until upstream `libcurl` introduces native `QUERY` method/redirect handling).
* `ext/session` and `session_cache_limiter()`.

---

## Future Scope

* **`ext/curl` integration:** Once `libcurl` adds native `QUERY` redirect support (avoiding the `CURLOPT_CUSTOMREQUEST` `303` pitfall), `ext/curl` can expose any new `CURLOPT_*` constants in a subsequent minor release.
* **Core `HttpMethod` Enum:** If PHP Core introduces a native `HttpMethod` enum in the future, `HttpMethod::Query` should be included from day one.

---

## Proposed Voting Choices

* **Primary Vote:** Accept the HTTP QUERY Method (RFC 10008) Support proposal for PHP 8.7? *(Requires 2/3 majority — Yes / No)*
* **Secondary Vote (Optional):** Emit an `E_WARNING` in `http_fopen_wrapper.c` when a `QUERY` request has a non-empty body and no `Content-Type` header? *(Requires 50%+1 majority — Yes / No)*

---

## Patches and Tests

* Implementation PR: *TBD (`php/php-src`)*
* Test suite: `ext/standard/tests/http/http_query_*.phpt` and `sapi/cli/tests/php_cli_server_query_*.phpt`

---

## References

1. IETF RFC 10008 — *The HTTP QUERY Method*: `[https://www.rfc-editor.org/rfc/rfc10008.html](https://www.rfc-editor.org/rfc/rfc10008.html)`
2. PHP 8.6 CLI Server `QUERY` support: `[https://github.com/php/php-src/pull/22615](https://github.com/php/php-src/pull/22615)`
3. PHP RFC: `request_parse_body()` (PHP 8.4): `[https://wiki.php.net/rfc/rfc1867-non-post](https://wiki.php.net/rfc/rfc1867-non-post)`
4. Guzzle RFC 10008 §2.5 redirect semantics: `[https://github.com/guzzle/guzzle/pull/3702](https://github.com/guzzle/guzzle/pull/3702)`
5. Laravel 13.19 / 13.35 `QUERY` support & Symfony 7.4 `CachingHttpClient` (`symfony/symfony#64874`)
