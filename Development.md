# Development

The repository is https://github.com/m4bwav/get-title-at-url, default branch `master`. Rules for contributors and AI agents alike are in [AGENTS.md](https://github.com/m4bwav/get-title-at-url/blob/master/AGENTS.md); the maintainer's notes, decisions and plans are under [ai-docs/](https://github.com/m4bwav/get-title-at-url/tree/master/ai-docs).

## Layout

| Path | What it is |
|---|---|
| `src/index.ts` | `getTitleAtUrl`: fetch, limits, charset detection, decoding |
| `src/extract-title.ts` | `extractTitle`: pure HTML to title, no imports |
| `src/errors.ts` | `GetTitleError` and the error codes |
| `src/cli.ts` | The command; the only file allowed Node-specific APIs |
| `test/` | unit, functional, CLI, package shape, consumer fixtures, live |
| `tsdown.config.ts` | The build: ES module, CommonJS and a declaration file for each |

## Build and test

tsdown needs Node 22.18 or newer (or 24) to build; the built package runs on Node 20 and up.

```sh
npm ci
npm run build          # dist/: index.mjs, index.cjs, index.d.mts, index.d.cts, cli.mjs
npm test               # build, then unit, functional, CLI and package-shape tests against both builds
npm run test:consumers # pack, install the tarball in scratch projects, run ESM, CJS, TypeScript and bin fixtures
npm run coverage       # c8; fails under 95% lines or 90% branches
npm run lint           # xo
npm run typecheck      # tsc --noEmit
npm run check          # publint, attw --pack, npm pack --dry-run
npm run test:live      # opt-in: example.com, google.com and yahoo.com
```

## Tests

The tests import `dist/`, never `src/`, and run each suite against both builds. Everything except `test:live` runs offline: a local fixture server (`test/helpers/fixture-server.js`) has one route per behaviour (redirects, encodings, timeouts, content types), and a new behaviour gets a new route rather than a call to a real site. On 2026-09-28, `npm test` passed 186 of 186 on Node 24.18 on Windows 11.

## Continuous integration

`ci.yml` runs on every push and pull request: lint, typecheck and the package checks, then the tests on Node 20, 22, 24 and 26 on Ubuntu, plus Node 24 on Windows and macOS, and the consumer fixtures. The branch ruleset on `master` requires the final `ci` job. `live.yml` runs the live checks weekly; a failure there usually means a real site changed its title. `verify-published.yml` installs a released version from npm and runs the consumer fixtures on Node 20 to 26 on three operating systems, Bun and Deno.

Dependabot opens npm and GitHub Actions updates weekly; actions are pinned to commit SHAs.

## Releasing

1. Add a dated heading for the version to `CHANGELOG.md` (the release workflow refuses "Unreleased").
2. `npm version <major|minor|patch>`, then `git push --follow-tags`.
3. `release.yml` builds, tests, stages the npm publish through trusted publishing (no token is stored anywhere) and creates the GitHub Release.
4. The maintainer approves the staged version on npmjs.com; nothing is published before that.
5. Run `verify-published.yml` with the version.

Releases carry npm provenance; `npm audit signatures` in a project that installed the package verifies it.

## How the wiki examples are checked

Every output on this wiki comes from a script that installs the published package from npm into a scratch folder and runs each example against a local test server. The script is kept in the repository as [ai-docs/notes/2026-09-28-wiki-verify.mjs](https://github.com/m4bwav/get-title-at-url/blob/master/ai-docs/notes/2026-09-28-wiki-verify.mjs); the note beside it says how the wiki was written and how to update it for a new version.

```sh
npm init -y
npm install get-title-at-url@3.0.0 typescript typescript6@npm:typescript@6 undici undici7@npm:undici@7
node wiki-verify.mjs > wiki-verify.out.txt
```

`typescript` and `undici` install their current releases: TypeScript 7.0.2 and undici 8.11.2 on 2026-09-30. The aliases put TypeScript 6 and undici 7 beside them, so the script runs the TypeScript examples and the proxy recipe with both majors.

For the old-version cases, install 2.0.0 and 1.1.8 in two more folders and pass them as `V2=<folder>` and `V1=<folder>`.

The wiki itself is a git repository, `https://github.com/m4bwav/get-title-at-url.wiki.git`, branch `master`; edits in the web UI and pushes land in the same place.
