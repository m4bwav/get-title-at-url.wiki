get-title-at-url fetches a web page and returns its title, from code or from the command line. It has no dependencies (it uses the runtime's own `fetch`) and ships ES module and CommonJS builds with types for both. It runs on Node 20 and newer and never throws: a failure comes back as an error with a code you can check. It reads titles; it is not a crawler, an HTML parser or a metadata scraper.

```sh
npm install get-title-at-url
```

```js
import getTitleAtUrl from 'get-title-at-url';

const result = await getTitleAtUrl('https://example.com/');
```

`result` is:

```json
{
  "title": "Example Domain",
  "url": "https://example.com/",
  "status": 200
}
```

Every output on this wiki was produced by get-title-at-url 3.0.0 installed from npm, run against a local test server that serves the pages each example describes. In the examples its address is shown as `https://example.com/`; the paths are the ones the test server used. [Development](Development#how-the-wiki-examples-are-checked) says how to run the same checks.

## Pages

- [Getting started](Getting-Started): install it with npm, pnpm, yarn, Bun or Deno, call it from ES modules, CommonJS or TypeScript, and make the first call.
- [API reference](API-Reference): `getTitleAtUrl`, its options and results, `extractTitle`, `GetTitleError` and every error code with its message.
- [Commands](Commands): the `get-title-at-url` command, its flags, output and exit codes.
- [How titles are found](How-Titles-Are-Found): redirects, content types, character encodings, which element the title comes from, how the site name is removed, and what the package refuses.
- [Recipes](Recipes): many URLs at once, proxies and custom agents, retries, tests without the network, browsers, shell scripts.
- [Versions and upgrading](Versions-and-Upgrading): every release since 2016 and how to move from 1.x or 2.x to 3.0.0.
- [FAQ](FAQ): CORS, sites that block bots, `instanceof` across ESM and CommonJS, why a title came back shorter than the page's.
- [Development](Development): building, the tests, CI, releasing, and how this wiki's examples are checked.

## Elsewhere

- The [README](https://github.com/m4bwav/get-title-at-url#readme) has the short version; npmjs.com shows the same file.
- The [CHANGELOG](https://github.com/m4bwav/get-title-at-url/blob/master/CHANGELOG.md) lists every release.
- The package page: https://www.npmjs.com/package/get-title-at-url
- Questions and bugs go to the [issues](https://github.com/m4bwav/get-title-at-url/issues).

The current version is 3.0.0 (2026-09-25). The package is MIT licensed.
