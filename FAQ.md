# FAQ

## Can I call it from a web page in the browser?

Only for sites that allow it. A browser lets a page read another site's HTML only when that site sends CORS headers permitting it, and most sites do not, so `fetch` fails and you get `NETWORK_ERROR`. That is what the 2018 report about yahoo.com was ([issue #3](https://github.com/m4bwav/get-title-at-url/issues/3)): the error was the browser's "No 'Access-Control-Allow-Origin' header", not the package. Fetch the page on your server and call `extractTitle` on the HTML ([Recipes](Recipes#in-a-browser)).

## Why is instanceof GetTitleError false?

The package ships two builds, one for `import` and one for `require`, and each has its own `GetTitleError` class. An app can load both: your ES module imports the package while a CommonJS dependency requires it. Then an error from one build is not an instance of the other build's class. In 3.0.0, `require('get-title-at-url').GetTitleError === (await import('get-title-at-url')).GetTitleError` is `false`. Check `error.code` (or `error.name === 'GetTitleError'`), which works everywhere.

## Why is the title shorter than the one in my browser tab?

The package removes what looks like the site's name: `Getting started | Acme Docs` becomes `Getting started`. It also cuts a real title that contains a dash with spaces around it: `Pros – and cons` becomes `Pros`. [How titles are found](How-Titles-Are-Found#removing-the-site-name) has the rules; [Recipes](Recipes#keep-the-whole-title) shows how to keep the whole title.

## Why do I get a different title from the one the page shows?

The package reads the HTML the server sends. A page that sets `document.title` from JavaScript, or a single-page app that fills in its `<title>` after loading, shows a title the package never sees. It also does not follow `<meta http-equiv="refresh">` or JavaScript redirects, only HTTP redirects.

## Why does a site answer 403 or a "please enable JavaScript" page?

Some sites block requests that do not come from a browser. The package identifies itself honestly (`User-Agent: get-title-at-url/3.0.0 (+https://github.com/m4bwav/get-title-at-url)`). You can send another `User-Agent` with the `headers` option, but respect the site's terms; a site behind a bot challenge will not serve its HTML to any plain HTTP client.

## Why NOT_HTML for a page that opens in my browser?

The server labels it as something else: a PDF, an image, JSON, `text/plain`. Browsers show those too, but they have no `<title>` to read. The error message names the type it got: `Expected an HTML page, got application/json`. A response with no `Content-Type` header at all is read as HTML.

## Is the timeout per request?

Per call. One timer covers connecting, every redirect and reading the body; the default is 10 seconds. `signal` aborts the same way, and both give `TIMEOUT`.

## Does it get the description, image or other metadata?

No. It returns the title only: `<title>`, `og:title` or `twitter:title`. For other metadata, use a full HTML parser or a metadata scraper.

## Does it work on Node 18?

`engines` says Node 20 or newer, and CI tests Node 20, 22, 24 and 26. Node 18 is not tested. 4.0.0, planned for on or after 2027-04-30, will require Node 24.

## Why did installing it print deprecation warnings?

That was 1.1.8. It depended at runtime on the deprecated request package, which brought warnings for request, har-validator and uuid 3 ([issue #6](https://github.com/m4bwav/get-title-at-url/issues/6)). 3.0.0 has no dependencies: npm adds one package and prints no warnings.

## Why does 2.0.0 fail with "does not provide an export named 'default'"?

A dependency of a dependency changed under it in 2024; there is no fix on the 2.x line. [Versions and upgrading](Versions-and-Upgrading#200-no-longer-installs-cleanly) explains, and moving to 3.0.0 is a small change for most callers.

## Is it safe to pass it URLs from users?

Not on its own. It fetches any `http:` or `https:` address, including `localhost`, private networks and cloud metadata endpoints. [Recipes](Recipes#on-a-server) says what a server has to check first.
