# Recipes

Each recipe below ran against get-title-at-url 3.0.0 from npm, with a local test server shown as `https://example.com/`, unless it says "not tested".

## Many URLs, a few at a time

`getTitleAtUrl` never rejects, so `Promise.all` is safe, but firing hundreds of requests at once is rude to the sites and to your network. A small pool keeps four going:

```js
import getTitleAtUrl from 'get-title-at-url';

async function titles(urls, concurrency = 4) {
  const results = new Array(urls.length);
  let next = 0;
  async function worker() {
    while (next < urls.length) {
      const index = next++;
      results[index] = await getTitleAtUrl(urls[index], {timeout: 5000});
    }
  }

  await Promise.all(Array.from({length: Math.min(concurrency, urls.length)}, worker));
  return results;
}

const results = await titles([
  'https://example.com/',
  'https://example.com/docs',
  'https://example.com/missing',
  'https://example.com/og-only',
  'https://example.com/json',
]);
console.log(results.map(r => r.title ?? r.error.code));
```

Output (results keep the order of the input):

```text
[
  'Example Domain',
  'Getting started',
  'HTTP_ERROR',
  'From og:title',
  'NOT_HTML'
]
```

## Retry what is worth retrying

`TIMEOUT`, `NETWORK_ERROR`, and `HTTP_ERROR` with status 429 or 5xx can succeed a moment later; `INVALID_URL`, `NOT_HTML`, `NO_TITLE` and a 404 will not.

```js
const retryable = new Set(['TIMEOUT', 'NETWORK_ERROR']);

async function getTitleWithRetry(url, {attempts = 3, delay = 100, ...options} = {}) {
  let result;
  for (let attempt = 1; attempt <= attempts; attempt++) {
    result = await getTitleAtUrl(url, options);
    const code = result.error?.code;
    const serverBusy = code === 'HTTP_ERROR' && (result.status === 429 || result.status >= 500);
    if (!code || !(retryable.has(code) || serverBusy)) {
      return result;
    }

    await new Promise(resolve => {
      setTimeout(resolve, delay * attempt);
    });
  }

  return result;
}
```

Against a page that answered `503` once and then `200`, it made two requests and returned:

```json
{
  "title": "Worked on try two",
  "url": "https://example.com/flaky",
  "status": 200
}
```

## Tests without the network

Pass a `fetch` that answers from a table. Nothing leaves the process, and the package's own parsing, error codes and site-name removal still run:

```js
const pages = new Map([['https://shop.test/', '<title>Shop | Test</title>']]);
const fakeFetch = async url => pages.has(url)
  ? new Response(pages.get(url), {headers: {'content-type': 'text/html'}})
  : new Response('', {status: 404, statusText: 'Not Found'});

await getTitleAtUrl('https://shop.test/', {fetch: fakeFetch});
//=> { title: 'Shop', url: 'https://shop.test/', status: 200 }

(await getTitleAtUrl('https://shop.test/gone', {fetch: fakeFetch})).error.message;
//=> 'HTTP 404 Not Found'
```

A hand-built `Response` has no URL of its own, so `url` in the result is the one you passed. The package's test suite uses a real local HTTP server instead ([Development](Development#tests)), which also covers redirects and timeouts.

## Turn a URL into a markdown link

```js
async function markdownLink(url) {
  const {title} = await getTitleAtUrl(url);
  return `[${title ?? url}](${url})`;
}

await markdownLink('https://example.com/docs');
//=> '[Getting started](https://example.com/docs)'

await markdownLink('https://example.com/no-title');
//=> '[https://example.com/no-title](https://example.com/no-title)'
```

A title can contain `]` or other markdown; escape it before putting it in a document that others edit.

## Keep the whole title

The library always removes what looks like a site name ([How titles are found](How-Titles-Are-Found#removing-the-site-name)). To keep everything, fetch the HTML yourself and call `extractTitle` with `clean: false`:

```js
import {extractTitle} from 'get-title-at-url';

const response = await fetch('https://example.com/docs');
extractTitle(await response.text(), {clean: false});
//=> 'Getting started | Acme Docs'
```

`response.text()` always decodes as UTF-8, so this loses the package's charset detection. Pages in Shift_JIS, GBK, windows-1252 and other legacy encodings come out garbled this way. For those, decode the body with a `TextDecoderStream` for the page's encoding:

```js
const response = await fetch('https://example.com/windows-1252');
let html = '';
for await (const chunk of response.body.pipeThrough(new TextDecoderStream('windows-1252'))) {
  html += chunk;
}

extractTitle(html, {clean: false});
//=> '“Curly” quotes – and € 5'
```

Node 20.20.2, 22.23.3, 24.13.0 and 24.18.0 all printed that. Avoid the shorter `new TextDecoder('windows-1252').decode(bytes)` for windows-1252. On Node 20.20.2 and 24.13.0 it decoded the bytes as latin1: the quotes, the dash and the euro sign came out as the control characters U+0093, U+0094, U+0096 and U+0080. Or skip the decoding and accept the cleaned title from `getTitleAtUrl`, which decodes windows-1252 itself and returned `“Curly” quotes` on all four.

## Through a proxy or with a custom agent

`options.fetch` is the hook. With undici's `ProxyAgent` (a separate package, `npm install undici`), take `fetch` from undici as well:

<!-- outputs: node>=22 -->
```js
import {fetch, ProxyAgent} from 'undici';

const dispatcher = new ProxyAgent('http://proxy.internal:3128');
await getTitleAtUrl('https://example.com/', {
  fetch: (url, init) => fetch(url, {...init, dispatcher}),
});
//=> { title: 'Example Domain', url: 'https://example.com/', status: 200 }
```

That result came through a local forward proxy standing in for `proxy.internal`, on 2026-09-29. It ran with undici 8.11.2 (what `npm install undici` installed that day) on Node 22.23.3 and 24.18.0. undici 8 needs Node 22.19 or newer: on Node 20.20.2, importing it threw `TypeError: webidl.util.markAsUncloneable is not a function`. On Node 20, install `undici@7`; 7.30.0 gave the same result on Node 20.20.2, 22.23.3 and 24.18.0. Only an `http:` page was fetched through the proxy; `https:` through a proxy was not tested.

Do not pass undici 8's `ProxyAgent` to Node's built-in `fetch`, as this page did before 2026-09-29. Node's `fetch` runs on its own, older copy of undici (7.28.0 in Node 24.18.0, 6.28.1 in Node 22.23.3). With undici 8's agent, every call came back as `NETWORK_ERROR` with the message `Request failed: fetch failed (invalid onRequestStart method)`. undici 7's `ProxyAgent` did work with the built-in `fetch` on all three Node versions.

Keep the `init` the package passes (headers, signal, `redirect: 'follow'`), or timeouts and the default headers stop working.

## In a browser

A browser page cannot read most other sites' HTML (CORS), so fetch it on your server and extract in the page. Not tested here beyond `extractTitle` itself, which needs no browser API:

```js
import {extractTitle} from 'get-title-at-url';

const response = await fetch(`/api/page?url=${encodeURIComponent(pageUrl)}`);
console.log(extractTitle(await response.text()));
```

## On a server

When the URL comes from users, the server fetches whatever they name: `http://169.254.169.254/` (cloud metadata), `http://localhost:6379/`, addresses on your private network. The package does not check addresses. Before calling it, resolve the host name and refuse loopback, link-local, private and unique-local ranges, and do it again for every redirect: pass a `fetch` that uses `redirect: 'manual'` and checks each `Location` before following it. Keep `timeout` and `maxBytes` low. (Pattern described, not tested here.)

## In a shell script

The command exits 0 with a title and 1 without one ([Commands](Commands#output-and-exit-codes)):

```sh
for url in https://example.com/ https://example.com/missing https://example.com/docs; do
  if title=$(get-title-at-url "$url" 2>/dev/null); then
    printf '%s\t%s\n' "$url" "$title"
  else
    printf '%s\t(no title)\n' "$url"
  fi
done
```

Output (tab-separated):

```text
https://example.com/	Example Domain
https://example.com/missing	(no title)
https://example.com/docs	Getting started
```

For the reason behind a failure, use `--json` and read `error.code` from stdout.
