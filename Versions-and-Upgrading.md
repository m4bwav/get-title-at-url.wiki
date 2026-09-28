# Versions and upgrading

Every release, from the npm registry's publish dates, and what changes for callers when moving to 3.0.0. The [CHANGELOG](https://github.com/m4bwav/get-title-at-url/blob/master/CHANGELOG.md) has the full list of changes.

## Releases

| Version | Published | Shape |
|---|---|---|
| 3.0.0 | 2026-09-25 | TypeScript, ES module and CommonJS builds with types, no dependencies, Node 20+. Promise of `{title, url, status}` or `{error, url, status?}`. |
| 3.0.0-beta.1 | 2026-09-25 | The release rehearsal; the same code as 3.0.0. |
| 2.0.0 | 2022-11-29 | ES module only, a promise of `{title, error, response, body}`, built on axios, article-title 4 and meow 11. |
| 1.1.5 to 1.1.8 | 2017-08-18 to 2019-11-25 | CommonJS, `getTitleAtUrl(url, callback)`, built on request, article-title 2, is-url and meow 3. Dependency updates and README fixes. |
| 1.1.0 to 1.1.4 | 2017-04-23 | The same shape; 404 pages handled. There is no 1.1.3. |
| 1.0.0 to 1.0.27 | 2016-05-06 to 2016-09-18 | The first releases: URL validation with is-url, tests, dependency updates. 22 versions; 1.0.3 and 1.0.12 to 1.0.16 were never published. |

`latest` is 3.0.0. None of the older versions is deprecated on npm (checked 2026-09-28). In the week to 2026-09-27, npm counted 275 downloads of 3.0.0, 144 of the beta, 63 of 2.0.0 and 14 of 1.1.8.

## 2.0.0 no longer installs cleanly

A fresh install of 2.0.0 cannot be imported. Run on 2026-09-28 with Node 24:

```text
SyntaxError: The requested module 'cheerio' does not provide an export named 'default'
```

2.0.0 depends on article-title 4, which imports cheerio's default export. npm resolves cheerio to the newest 1.x (1.2.0 on that day), and cheerio 1.0.0 removed that export in August 2024. A project whose lockfile still pins an older cheerio keeps working until the lockfile is regenerated. There is no fix on the 2.x line: move to 3.0.0.

## From 2.x to 3.0.0

```js
// 2.x and 3.0.0 alike
import getTitleAtUrl from 'get-title-at-url';
const {title, error} = await getTitleAtUrl(url);
```

That line keeps working. What changes:

| In 2.x | In 3.0.0 |
|---|---|
| No `engines` field in its package.json | Node 20 or newer (`engines`) |
| ES module only | ES module and CommonJS, both with types |
| Result `{title, error, response, body}` | `{title, url, status}` on success, `{error, url, status?}` on failure. Read the final URL from `url` and the status from `status`; the response object and body are gone. |
| `error` was the string `'Unexpected response'` or an AxiosError | `error` is always a `GetTitleError`; check `error.code` ([API reference](API-Reference#errors)) |
| An invalid URL threw | It resolves with `error.code === 'INVALID_URL'`; the promise never rejects |
| The title could be the page's first heading (article-title's choice) | The `<title>` element, then `og:title`, then `twitter:title`; headings are never used |
| article-title removed site names by its own rules, which could split a hyphenated word | Only at a separator with a space on each side, so "Node-API docs" stays whole |
| Any response was searched for a title | Non-HTML responses fail with `NOT_HTML`, and at most 1 MiB is read |
| No encoding detection of its own | The encoding is detected from the byte order mark, the header and `<meta>`, so Shift_JIS, GBK and windows-1252 pages come out right |
| CLI errors on stdout, exit 0 | CLI errors on stderr, exit 1; bad usage exit 2; `--json`, `--timeout`, `--version` |

## From 1.x to 3.0.0

1.x took a callback, called as `(title, error)`. Run on 2026-09-28, 1.1.8 against the same test server gave:

| Page | 1.1.8 callback arguments | 3.0.0 result |
|---|---|---|
| `Getting started \| Acme Docs` | `title = 'Getting started'`, `error = null` | `{title: 'Getting started', url, status: 200}` |
| a 404 | `title = undefined`, `error = 404` (the status as a number) | `{error: GetTitleError HTTP_ERROR 'HTTP 404 Not Found', url, status: 404}` |

The change:

```js
// 1.x
const getTitleAtUrl = require('get-title-at-url');
getTitleAtUrl(url, (title, error) => {
  if (error) {
    console.error(error);
  } else {
    console.log(title);
  }
});

// 3.0.0, still CommonJS
const {getTitleAtUrl} = require('get-title-at-url');
getTitleAtUrl(url).then(({title, error}) => {
  if (error) {
    console.error(error.code, error.message);
  } else {
    console.log(title);
  }
});
```

`require('get-title-at-url')` returns an object in 3.0.0, not the function: take `getTitleAtUrl` (or `default`) from it. The callback's argument order was title first, error second; 3.0.0 has one result object instead. Everything in the 2.x table applies too. 1.1.8 also pulled in the deprecated request package and its warnings ([issue #6](https://github.com/m4bwav/get-title-at-url/issues/6)); 3.0.0 installs one package and nothing else.

## Support

Only 3.x gets fixes ([SECURITY.md](https://github.com/m4bwav/get-title-at-url/blob/master/SECURITY.md)). Node 20 stays supported until 4.0.0, which is planned for on or after 2027-04-30 (Node 22's end of life) with Node 24 as the floor.
