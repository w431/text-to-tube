# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Text to Tube is a Manifest V3 Chrome extension that searches YouTube for the selected text, from the right-click menu, the toolbar icon or a keyboard shortcut. It has no runtime dependencies.

## Commands

Requires Node.js 24 or newer.

```sh
npm ci
npm run build           # compile into dist/, which you load unpacked at chrome://extensions
npm run watch           # rebuild on source changes
npm run lint            # Biome formatting and lint; `npx biome check --write .` applies fixes
npm test                # unit tests against a fresh temporary build
npm test -- --test-name-pattern="toolbar"   # tests whose name matches
npm run check           # lint + tests; also the pre-commit hook
npm run coverage        # 100% line, branch and function coverage of background.js
npm run test:browser    # check, package, then load the ZIP in Google Chrome
npm run package && npm run test:e2e   # native menu suite, Linux only; see README for apt packages
```

CI runs `coverage`, `test:browser` and `test:e2e`. The pre-commit hook does not enforce coverage, so run `npm run coverage` after changing `src/background.ts`.

Run tests through `npm test`. Running `node --test` directly reads whatever is in `dist/`, which may be stale.

## Architecture

**Search flow (`src/background.ts`).** All three entry points end in `openResults`, which reads preferences, normalizes whitespace and opens the tab. The toolbar and shortcut read the selection from the main frame with `chrome.scripting.executeScript`. The menu receives `selectionText` from Chrome, but Chrome can strip its outer whitespace, so the worker rereads the clicked frame and uses that text only if it matches after trimming. If script access is blocked, the menu falls back to Chrome's text and the other two do nothing.

**Settings (`src/options.ts`, `src/static/options.html`).** Each checkbox's `id` is its `chrome.storage.local` key, and its `checked` attribute in the HTML is its default. The worker encodes the same default separately (`cleanSelection !== false`, `backgroundTab !== true`), so change both together.

**Build and tests.** `scripts/build.js` runs `tsc`, then copies `src/static/` and `src/_locales/`. Unit tests run the compiled worker in a `node:vm` context with a hand-written `chrome` mock (`load()` in `test/extension.test.js`), so a new Chrome API in the worker needs a mock there. `src/options.ts` is covered only by `test:e2e`. The integration suites test the packaged ZIP and compare it with `dist/`, so repackage after any source change.

## Constraints

- Source files compile as classic scripts. Do not add `import` or `export`, which would turn them into modules. Top-level names in `background.ts` and `options.ts` share one TypeScript scope and must not collide.
- `searchYouTube` must stay a global function: `integration/chrome.js` calls it through `globalThis`.
- `selectedText` is serialized and injected into the page, so it cannot reference anything outside its own body. It must never return password field contents.
- Tests pin the exact permission list, the absence of host permissions, and the exact files in the ZIP (`integration/archive.js`). Update them when adding a permission, shipped file or locale.
- User-facing strings go in every `src/_locales/*/messages.json`. The options page fills elements from their `data-msg` attribute.
- Never store selections or searches. A new permission needs an explanation and a `PRIVACY.md` update in the same change.
- Someone who never opens settings must keep seeing one familiar menu command after every update. Extra menu actions are opt-in (`ROADMAP.md`).

## Workflow

- `develop` is the default branch. Use one branch and pull request per issue, and link the issue.
- Keep the version identical in `package.json`, `package-lock.json` and `src/static/manifest.json`, and add user-visible changes to `CHANGELOG.md`.
- Pushing a `v<version>` tag publishes a GitHub release. Uploading the ZIP to the Chrome Web Store is manual.
- The PNG icons are generated from `branding/text-to-tube.svg` by `npm run branding -- --icons-only`, which needs Google Chrome.
