# Contributing

Thanks for looking. Creel is a small project with one maintainer, so a little coordination saves
both of us time.

- **Bugs:** open an issue with the site (or a minimal page) where it happens, what you expected
  and what Creel recorded. A fix is welcome as a pull request.
- **Features:** open an issue first. Not every idea fits, and it is better to find out before you
  write the code.
- **Security:** never in a public issue. See [SECURITY.md](SECURITY.md).

## Build it

You need [bun](https://bun.sh) and [just](https://just.systems).

```sh
bun install
just dist          # production build in dist/, plus dist.zip
```

Load `dist/` in Chrome: open `chrome://extensions`, turn on Developer mode and choose
**Load unpacked**.

Other scripts:

```sh
bun run start      # vite dev build
bun run build      # production build in dist/ (what just dist runs first)
bun run typecheck  # tsc --noEmit
bun run check      # oxlint with safe fixes, then knip for unused exports and dependencies
bun test           # unit tests in src/
bun run e2e        # Playwright against dist/
```

`bun run e2e` needs Chromium: run `bunx playwright install chromium` once (on NixOS, `direnv allow`
and `flake.nix` provide it).

## How the code is laid out

- `src/capture/page.ts` runs in the page's own JavaScript world from `document_start` and wraps
  `fetch` and `XMLHttpRequest`. `src/capture/relay.ts` validates what it posts and forwards it to
  the service worker.
- `src/background/sw.ts` is the only writer: the session, script registration, IndexedDB, the badge
  and the download.
- `src/offscreen/` builds the ZIP and hands back a blob URL. `src/popup/` only renders state.
- `src/lib/` holds the shared pieces: types, file names, same-site matching, messages, storage,
  the ZIP and the consent notice.

`page.js` and `relay.js` are built with `bun build --format=iife` into `dist/capture/`, so they
are not web-accessible. Keep `tldts` and `src/lib/same-site.ts` out of `src/capture/`: they would
add about 100 kB to every recorded page. [CLAUDE.md](CLAUDE.md) lists the rest of the rules.

## Releases

CI (`.github/workflows/ci.yml`) checks every pull request and push: lint, types, unit tests,
build, end-to-end tests and the pull request title. release-please opens the release PR from
commit messages. Each release then goes through the shared
[`meysam81/extension-publish`](https://github.com/meysam81/extension-publish) workflow: once a
reviewer approves the `chrome-web-store` environment, it attaches `creel.zip` and a signed
`creel.crx` to the release, uploads the build to the Chrome Web Store and submits it for review.
The store images are attached as `creel-store-images.zip`. The workflow reads the repository
variables `CHROME_PUBLISHER_ID` and `CHROME_EXTENSION_ID` and the secrets `GOOGLE_CLIENT_ID`,
`GOOGLE_CLIENT_SECRET`, `GOOGLE_REFRESH_TOKEN` and `CHROME_SIGNING_PRIVATE_KEY`. The store listing
itself is edited by hand in the dashboard.

## Pull requests

- Keep a pull request to one change, with tests for what it changes.
- Run `bun run typecheck`, `bun run check` and `bun test` before you push.
- Write the pull request title as a [Conventional Commit](https://www.conventionalcommits.org)
  (`fix: ...`, `feat: ...`): CI checks it, and releases and the changelog are generated from them.

## License

By contributing you agree that your contribution is licensed under the
[Apache-2.0 license](LICENSE), the license of this project.
