# Commands

The package installs one command, `get-title-at-url`. Run it without installing:

```sh
npx get-title-at-url https://example.com/
```

or install it once with `npm install --global get-title-at-url`. It needs Node 20 or newer. The outputs below come from the published 3.0.0 bin, run against a local test server shown as `https://example.com/`.

## Usage

`get-title-at-url --help` prints this on stdout and exits 0:

```text

  Get the title of the web page at a URL.

  Usage
    $ get-title-at-url <url> [--timeout <ms>] [--json]

  Options
    --timeout <ms>  Give up after this many milliseconds (default 10000)
    --json          Print the whole result as JSON, even on failure
    --help, -h      Show this help
    --version, -v   Show the version

  Exit codes
    0  the title was printed
    1  the page could not be fetched or has no title
    2  bad usage

  Example
    $ get-title-at-url https://example.com/
    Example Domain

```

| Flag | What it does |
|---|---|
| `--timeout <ms>` or `--timeout=<ms>` | A positive number of milliseconds. `0`, a negative number or a word is bad usage (exit 2). |
| `--json` | Print the whole result as JSON on stdout, on success and on failure. |
| `--help`, `-h` | The text above. |
| `--version`, `-v` | The installed version, for example `3.0.0`. |

One URL per call. The command follows redirects and reads at most 1 MiB, like the library with its defaults; `--timeout` is the only option it passes on.

## Output and exit codes

| Outcome | stdout | stderr | Exit |
|---|---|---|---|
| A title | the title | nothing | 0 |
| No title (any error code) | nothing | `error: <message>` | 1 |
| No title, with `--json` | the result as JSON | nothing | 1 |
| Bad usage | nothing | `error: <problem>`, then the help text | 2 |

A title:

```text
$ get-title-at-url https://example.com/
Example Domain
$ echo $?
0
```

With `--json`:

```text
$ get-title-at-url https://example.com/ --json
{
  "title": "Example Domain",
  "url": "https://example.com/",
  "status": 200
}
```

A failure with `--json` still goes to stdout, and the exit code is 1:

```text
$ get-title-at-url https://example.com/missing --json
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

Failures without `--json`, each on stderr with exit code 1:

```text
$ get-title-at-url https://example.com/no-title
error: The page has no title

$ get-title-at-url https://example.com/json
error: Expected an HTML page, got application/json

$ get-title-at-url example.com
error: Invalid URL "example.com": expected an absolute http: or https: URL

$ get-title-at-url https://example.com/slow --timeout 200
error: Timed out after 200 ms
```

Bad usage, each followed by the help text on stderr, exit code 2:

```text
$ get-title-at-url
error: a URL is required

$ get-title-at-url https://example.com/ https://example.com/docs
error: give one URL at a time

$ get-title-at-url https://example.com/ --timeout soon
error: --timeout takes a positive number of milliseconds, not "soon"

$ get-title-at-url https://example.com/ --timeout 0
error: --timeout takes a positive number of milliseconds, not "0"

$ get-title-at-url https://example.com/ --verbose
error: Unknown option '--verbose'. To specify a positional argument starting with a '-', place it at the end of the command after '--', as in '-- "--verbose"
```

The last message comes from Node's own argument parser (`node:util` `parseArgs`), unchanged.

## In scripts

Exit code 1 covers every way of not getting a title, so a script can branch on it and read the reason from stderr, or use `--json` and read `error.code`. [Recipes](Recipes#in-a-shell-script) has examples.
