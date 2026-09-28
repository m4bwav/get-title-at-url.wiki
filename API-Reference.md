# API reference

The package exports three values and five types, the same from `import` and `require`. This page describes 3.0.0. The "Since" column says which version introduced each item; everything but the default export is new in 3.0.0 ([Versions and upgrading](Versions-and-Upgrading)).

| Export | Kind | Since |
|---|---|---|
| `default` | function, the same as `getTitleAtUrl` | 1.0.0 (a callback until 2.0.0, a promise since) |
| `getTitleAtUrl` | function | 3.0.0 as a named export |
| `extractTitle` | function | 3.0.0 |
| `GetTitleError` | class | 3.0.0 |
| `GetTitleOptions`, `GetTitleResult`, `GetTitleErrorCode`, `GetTitleErrorDetails`, `ExtractTitleOptions` | types | 3.0.0 |

## getTitleAtUrl(url, options?)

```ts
function getTitleAtUrl(url: string | URL, options?: GetTitleOptions): Promise<GetTitleResult>
```

Fetches the page, follows redirects, reads at most `maxBytes` of the body, decodes it and returns the title. The promise never rejects: every failure, including a bad URL, an option that throws when read, or a runtime without `fetch`, resolves with an `error`.

`url` is an absolute `http:` or `https:` URL, as a string or a `URL` object. JavaScript callers may pass anything; a value that is not such a URL resolves with `INVALID_URL`.

### The result

On success:

```json
{
  "title": "Example Domain",
  "url": "https://example.com/",
  "status": 200
}
```

| Field | Type | What it is |
|---|---|---|
| `title` | `string` | The page's title with the site name removed ([How titles are found](How-Titles-Are-Found#removing-the-site-name)). Never empty. |
| `url` | `string` | The final URL after redirects. |
| `status` | `number` | The HTTP status of the final response (200 to 299). |

On failure:

```json
{
  "error": {
    "name": "GetTitleError",
    "code": "HTTP_ERROR",
    "message": "HTTP 404 Not Found",
    "status": 404,
    "url": "https://example.com/missing"
  },
  "url": "https://example.com/missing",
  "status": 404
}
```

| Field | Type | What it is |
|---|---|---|
| `error` | `GetTitleError` | Why there is no title. |
| `url` | `string` | The final URL when a response arrived, else the URL as given (for `INVALID_URL`, the input as a string; past 200 characters it is cut there and `…` added). |
| `status` | `number`, optional | Present when a response arrived: `HTTP_ERROR`, `NOT_HTML`, `NO_TITLE`. |

Both outputs above are `JSON.stringify(result, undefined, 2)`. `title` and `error` are never both set, which is what lets TypeScript narrow on `result.error`.

### Options

| Option | Type | Default | What it does |
|---|---|---|---|
| `timeout` | `number` | `10000` | Milliseconds before the request is aborted with `TIMEOUT`. Truncated to a whole number, negative values count as 0, values over 2,147,483,647 (about 24.8 days) are capped there, and a value that is not a number (`NaN`, a string) means the default. There is no "no timeout" value. |
| `signal` | `AbortSignal` | none | Aborts the request from outside, together with `timeout`. An aborted request fails with `TIMEOUT` and the message `The request was aborted`, also when the signal was already aborted. |
| `headers` | `Record<string, string>` | none | Extra request headers, set over the defaults. Names are case-insensitive: `{'User-Agent': 'my-bot/1.0'}` replaces the default user agent. |
| `fetch` | `typeof fetch` | `globalThis.fetch` | The function that makes the request: a proxy, a custom agent, a test double. It is called as a plain function with `(url, {headers, signal, redirect: 'follow'})`. |
| `maxBytes` | `number` | `1048576` (1 MiB) | Stop reading the body after this many bytes. A title that starts after the limit is not found (`NO_TITLE`). |

The default request headers, as a test server received them:

```text
User-Agent: get-title-at-url/3.0.0 (+https://github.com/m4bwav/get-title-at-url)
Accept: text/html,application/xhtml+xml;q=0.9,*/*;q=0.1
```

A `fetch` that builds its `Response` by hand leaves `response.url` empty; the result's `url` is then the URL you asked for:

```js
await getTitleAtUrl('https://example.com/', {
  fetch: async () => new Response('<title>From my fetch</title>', {headers: {'content-type': 'text/html'}}),
});
```

```json
{
  "title": "From my fetch",
  "url": "https://example.com/",
  "status": 200
}
```

## Errors

`error` is a `GetTitleError` with a `code`. The messages below are exactly what 3.0.0 produced; match on `code`, not on the message.

| `code` | When | `status` | Example `message` |
|---|---|---|---|
| `INVALID_URL` | The input is not an absolute `http:` or `https:` URL: `example.com`, `ftp://example.com/file`, `''`, `42`. | no | `Invalid URL "example.com": expected an absolute http: or https: URL` |
| `HTTP_ERROR` | The final response's status is outside 200 to 299. | yes | `HTTP 404 Not Found`, `HTTP 500 Internal Server Error` |
| `NETWORK_ERROR` | No response arrived: refused connection, DNS, TLS, too many redirects, a custom `fetch` that threw, or no `fetch` at all. | no | `Request failed: fetch failed (connect ECONNREFUSED 127.0.0.1:9)`, `Request failed: fetch failed (redirect count exceeded)`, `Request failed: proxy refused`, `There is no fetch in this runtime; pass one as options.fetch` |
| `TIMEOUT` | `timeout` ran out, or `signal` aborted. | no | `Timed out after 200 ms`, `The request was aborted` |
| `NOT_HTML` | The response's media type is neither `text/html` nor `application/xhtml+xml`. A response with no `Content-Type` at all is read as HTML. | yes | `Expected an HTML page, got application/json` |
| `NO_TITLE` | The page (or the first `maxBytes` of it) has no usable title. | yes (200 to 299) | `The page has no title` |

For `NETWORK_ERROR`, the message adds the reason `fetch` put in its error's `cause` in brackets. The original error stays on `error.cause`: for a refused connection, `TypeError: fetch failed`, whose own `cause` is `Error: connect ECONNREFUSED 127.0.0.1:9`.

## GetTitleError

```ts
class GetTitleError extends Error {
  readonly code: GetTitleErrorCode;
  readonly status?: number;
  readonly url?: string;
  constructor(code: GetTitleErrorCode, message: string, details?: GetTitleErrorDetails);
  toJSON(): {name: string; code: GetTitleErrorCode; message: string; status?: number; url?: string};
}
```

- `name` is `'GetTitleError'`; `error instanceof Error` is true.
- `status` and `url` are set only when known; `details.cause` becomes the standard `error.cause`.
- `toJSON()` keeps `name`, `code` and `message` in `JSON.stringify` output (an error's own `message` is not enumerable, so without it the message would vanish). `cause` is left out.
- You can construct one, for example in a test double:

```js
const error = new GetTitleError('NO_TITLE', 'custom', {status: 200, url: 'https://example.com/'});
JSON.stringify(error);
```

```json
{"name":"GetTitleError","code":"NO_TITLE","message":"custom","status":200,"url":"https://example.com/"}
```

The class from `require('get-title-at-url')` and the class from `import` are two different classes ([FAQ](FAQ#why-is-instanceof-gettitleerror-false)).

## extractTitle(html, options?)

```ts
function extractTitle(html: string, options?: ExtractTitleOptions): string | undefined
```

Returns the title of an HTML string, or `undefined` when there is none. Synchronous and pure: no network, no DOM, no runtime-specific API, so it runs anywhere, browsers included. `getTitleAtUrl` uses it on the decoded page.

| Option | Type | Default | What it does |
|---|---|---|---|
| `clean` | `boolean` | `true` | Remove the site name. With `false` the title comes back as a browser shows it: character references decoded, whitespace collapsed. |

```js
extractTitle('<title>Getting started | Acme Docs</title>');
//=> 'Getting started'

extractTitle('<title>Getting started | Acme Docs</title>', {clean: false});
//=> 'Getting started | Acme Docs'

extractTitle('<p>no title here</p>');
//=> undefined

extractTitle('<title>Never closed');
//=> undefined
```

[How titles are found](How-Titles-Are-Found) has the rules it follows.
