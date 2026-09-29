# How titles are found

What `getTitleAtUrl` does between the URL and the title, in order, and what it refuses. Each rule has an example produced by 3.0.0; the pages were served by a local test server shown as `https://example.com/`.

## 1. The request

- Only absolute `http:` and `https:` URLs are fetched. Anything else resolves with `INVALID_URL` before any request is made: no scheme (`example.com`), another scheme (`ftp:`, `file:`, `data:`), an empty string, a number.
- One `GET` with the default `User-Agent` and `Accept` headers ([API reference](API-Reference#options)), through the runtime's `fetch` or yours.
- Redirects are followed, as `fetch` follows them (Node's `fetch` gives up after 20). The result's `url` is where the redirects ended:

```json
{
  "title": "Example Domain",
  "url": "https://example.com/",
  "status": 200
}
```

  That is the result for `https://example.com/redirect`, which answers `301` with `Location: /`. A redirect loop ends in `NETWORK_ERROR` with the message `Request failed: fetch failed (redirect count exceeded)`.
- The timer covers the whole call: connecting, redirects and reading the body. The default is 10 seconds.

## 2. The response

- A status outside 200 to 299 after redirects is `HTTP_ERROR`, whatever the body holds. A custom 404 page with a `<title>` still gives `HTTP 404 Not Found`, and its body is not read.
- The media type must be `text/html` or `application/xhtml+xml` (parameters such as `charset` are ignored, case does not matter). Anything else is `NOT_HTML`, and the body is not read: `Expected an HTML page, got application/json`.
- A response with no `Content-Type` header is treated as HTML and read. A page served that way returned its title normally.

## 3. Reading the body

At most `maxBytes` bytes are read (1 MiB by default), then the download is cancelled. A title placed after that point is not found: on a 1.3 MB page with its `<title>` at the end, the default gave `NO_TITLE`, and `{maxBytes: 2_000_000}` gave the title. Real pages put the title in `<head>`, near the start.

## 4. The character encoding

The bytes are decoded with the first encoding found, in the order HTML itself uses:

1. A byte order mark: UTF-8, UTF-16LE or UTF-16BE.
2. The `charset` parameter of the `Content-Type` header.
3. A `<meta charset>` or `<meta http-equiv="Content-Type" content="...; charset=...">` in the first 1024 bytes. A `<meta>` that claims UTF-16 is read as UTF-8, as browsers do, because a declaration found by reading bytes as ASCII cannot be describing UTF-16.
4. UTF-8.

Results from 3.0.0:

| Page | Title returned |
|---|---|
| Shift_JIS bytes, `Content-Type: text/html`, `<meta charset="shift_jis">` | `太宰治 走れメロス` |
| UTF-16LE with a byte order mark, `Content-Type: text/html` | `UTF-16 with a byte order mark` |
| windows-1252 bytes 0x93 and 0x94, `charset=windows-1252` in the header | `“Curly” quotes` |

windows-1252 (which is also what HTML means by `latin1`, `iso-8859-1` and `us-ascii`) is decoded by the package itself. On some Node releases, a one-shot `new TextDecoder('windows-1252').decode(bytes)` turns the bytes 0x80 to 0x9F into control characters, where they should be curly quotes, dashes and the euro sign. A Latin-1 shortcut brought this into Node 20.18.3, 22.13.0 and 23.4.0; earlier releases decode correctly. The report is [nodejs/node#56542](https://github.com/nodejs/node/issues/56542). It was fixed in 22.22.1, 24.13.1 and 25.4.0 ([nodejs/node#60893](https://github.com/nodejs/node/pull/60893)); Node 20 never got the fix. Of the versions run for this wiki, 20.20.2 and 24.13.0 gave the control characters, and 22.23.3 and 24.18.0 gave the right text. [Recipes](Recipes#keep-the-whole-title) shows a streaming decoder that gave the right text on all four. An encoding the runtime does not know falls back to UTF-8.

## 5. Choosing the title

The first of these that is not blank after decoding:

1. The first `<title>` element in the document. Tag names are case-insensitive (`<TITLE lang="en">` counts). A `<title>` inside a comment, `<script>`, `<style>`, `<template>` or inline `<svg>` is not the document's and is skipped. A `<title>` that is never closed does not count.
2. `<meta property="og:title" content="...">`. `name="og:title"` works too.
3. `<meta name="twitter:title" content="...">`.

When two meta tags carry the same key, the first wins. If none gives a title, the result is `NO_TITLE`. Headings are never used: a page whose `<h1>` differs from its `<title>` returns the `<title>`.

A page with all three hidden titles and one real one:

```html
<!-- <title>In a comment</title> -->
<script>document.title = "<title>In a script</title>"</script>
<svg><title>In an SVG</title></svg>
<title>The document title</title>
```

gives `The document title`. A `<title>` holding only spaces falls through to `og:title`.

## 6. Cleaning the text

As `document.title` does in a browser:

- Character references are decoded: `&amp;`, `&copy;`, `&hellip;`, `&#8212;`, `&#x263A;`, and the other named references for Latin-1 plus about fifty common ones (dashes, quotes, `&trade;`, `&euro;`, arrows). A named reference needs its semicolon, so `AT&T` stays as written. An unknown name, such as `&nosuch;`, also stays as written.
- Numeric references 128 to 159 mean the windows-1252 characters: `&#150;` is `–`.
- Whitespace, including non-breaking spaces, collapses to single spaces and is trimmed.

`<title>Tom &amp; Jerry &copy; 2026 &hellip; AT&T &nosuch;</title>` gives `Tom & Jerry © 2026 … AT&T &nosuch;`.

## Removing the site name

Pages often add their site's name to the title. Unless `extractTitle` is called with `{clean: false}` (the library always cleans), one of two rules removes it:

1. When the page declares `<meta property="og:site_name">` and the title starts or ends with exactly that name next to a separator, the name and separator are removed. The match ignores case. `Acme Docs - Getting started` with `og:site_name` `Acme Docs` gives `Getting started`; so does `Pricing | ACME` with `acme`.
2. Otherwise, including when `og:site_name` is present but does not match, the title is split at the first separator and the first part is kept, but only when that part has at least four characters.

A separator is one of `|`, `-`, `–`, `—`, `·`, `»`, `::` with a space on each side. Without the spaces it is part of a word.

| Title | Result |
|---|---|
| `Getting started \| Acme Docs` | `Getting started` |
| `Home \| Acme` | `Home` |
| `FAQ \| Acme` | `FAQ \| Acme` (first part under four characters) |
| `API \| Acme` | `API \| Acme` |
| `Install - Guide - Acme` | `Install` |
| `Node-API docs` | `Node-API docs` |
| `Release notes\|Acme` | `Release notes\|Acme` (no spaces) |
| `Pricing — Acme Cloud`, `og:site_name` `Acme` | `Pricing` (no exact match, so rule 2) |

The second rule cannot tell a site name from a title that contains a spaced dash. `Pros – and cons` gives `Pros`, and a windows-1252 page titled `“Curly” quotes – and € 5` gives `“Curly” quotes`. When that matters, fetch the HTML yourself and call `extractTitle(html, {clean: false})` ([Recipes](Recipes#keep-the-whole-title)).

## What it refuses

- Schemes other than `http:` and `https:` (`INVALID_URL`).
- Bodies that are not HTML (`NOT_HTML`), without reading them: images, PDFs, JSON and feeds.
- More than `maxBytes` of any page.
- Running scripts. The title a page sets with JavaScript after loading is not seen; only the HTML the server sent counts.
- Throwing. Every failure is a result with an `error`, so `await` never needs a `try`.

It does not check whether a URL is safe to fetch. A server that passes user-supplied URLs to it must block private and internal addresses itself ([Recipes](Recipes#on-a-server)).
