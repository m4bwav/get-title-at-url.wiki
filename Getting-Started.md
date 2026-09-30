# Getting started

## Install

```sh
npm install get-title-at-url
pnpm add get-title-at-url
yarn add get-title-at-url
bun add get-title-at-url
```

The package has no runtime dependencies, so an install adds exactly one package. In an empty project, npm 11 prints:

<!-- outputs: skip (npm's own output, with a timing; from a manual install on 2026-09-28, not the verification script) -->
```text
added 1 package, and audited 2 packages in 432ms
found 0 vulnerabilities
```

It needs Node 20 or newer (`engines` says `>=20`). The npm install was run for this page. pnpm, yarn and Bun were not installed on the machine that checked it, so those three lines are the tools' standard commands, not tested here. The package's own release checks install it from npm on Bun and Deno (see [Development](Development#continuous-integration)).

## ES modules

```js
import getTitleAtUrl from 'get-title-at-url';

const {title, error} = await getTitleAtUrl('https://example.com/');
console.log(title ?? error.message);
```

Output:

```text
Example Domain
```

The named export is the same function: `import {getTitleAtUrl} from 'get-title-at-url'`. The other exports are `extractTitle` and `GetTitleError`.

## CommonJS

```js
const {getTitleAtUrl} = require('get-title-at-url');

getTitleAtUrl('https://example.com/').then(({title}) => {
  console.log(title);
});
```

Output:

```text
Example Domain
```

`require()` loads a separate CommonJS build (`dist/index.cjs`), so it works on every supported Node version, including those that cannot `require()` an ES module. It returns `default`, `getTitleAtUrl`, `extractTitle` and `GetTitleError`; `default` and `getTitleAtUrl` are the same function. One consequence of the two builds: the `GetTitleError` class you get from `require` is not the one you get from `import`, so check `error.code` rather than `instanceof` when both module systems load the package ([FAQ](FAQ#why-is-instanceof-gettitleerror-false)).

## TypeScript

The types ship in the package (`dist/index.d.mts` and `dist/index.d.cts`), one for each build. The result is a union that narrows on `error`:

```ts
import getTitleAtUrl, {type GetTitleResult, type GetTitleErrorCode} from 'get-title-at-url';

const result: GetTitleResult = await getTitleAtUrl('https://example.com/');
if (result.error) {
  const code: GetTitleErrorCode = result.error.code;
  const status: number | undefined = result.status;
  console.log(code, status);
} else {
  const title: string = result.title;
  const status: number = result.status;
  console.log(title, status);
}
```

This file compiles with no errors with `--strict --module nodenext --moduleResolution nodenext`. On 2026-09-30 it did so under TypeScript 7.0.2 (what `npm install typescript` gave) and TypeScript 6.0.3, on Node 20.20.2, 22.23.3 and 24.18.0. Exported types: `GetTitleOptions`, `GetTitleResult`, `GetTitleErrorCode`, `GetTitleErrorDetails` and `ExtractTitleOptions`.

## Deno

```ts
import getTitleAtUrl from 'npm:get-title-at-url';

const {title} = await getTitleAtUrl('https://example.com/');
```

Run it with `--allow-net`. Not run for this page; the package's release checks run it on Deno.

## Browsers and edge runtimes

`getTitleAtUrl` needs only `fetch`, `Headers`, `AbortSignal`, `TextDecoder` and `URL`, so Cloudflare Workers, Deno Deploy and Vercel or Netlify edge functions can call it directly (not tested here).

A page in a browser can read another site's HTML only when that site allows it with CORS headers, and most sites do not. There, fetch the HTML through your own server and pass it to `extractTitle`, which is synchronous and needs nothing from the runtime. [Recipes](Recipes#in-a-browser) has the pattern.

## From the command line

```sh
npx get-title-at-url https://example.com/
```

Output:

```text
Example Domain
```

[Commands](Commands) has the flags, JSON output and exit codes.

## Next

- [API reference](API-Reference) for every option and error.
- [How titles are found](How-Titles-Are-Found) for what the title will be on a given page.
