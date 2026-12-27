# Contributing to Text to Tube

Bug reports, ideas, translations and pull requests are welcome.

## Before you start

- [Open an issue](https://github.com/w431/text-to-tube/issues/new/choose) for a bug, an idea or a translation. Report security problems [privately](https://github.com/w431/text-to-tube/security/advisories/new).
- For anything larger than a small fix, agree on the approach in an issue before writing code. The [roadmap](ROADMAP.md) lists planned work.

## Make a change

1. Fork the repository and create a branch from `develop`.
2. Follow the [development setup](README.md#development) to build the extension and load it in Chrome.
3. Keep each pull request to one issue and link it.
4. Run `npm run check`. If you changed `src/background.ts`, also run `npm run coverage`, which requires 100%.
5. Open the pull request against `develop` and fill in the template. The full browser suite runs on GitHub, sometimes only after a maintainer approves the run.

## Changelog

If people using the extension will notice your change, add a line to the unreleased section at the top of [CHANGELOG.md](CHANGELOG.md). A new language counts. Documentation, tests and internal cleanup do not need one. Leave version numbers alone; they change at release time.

## Project rules

- The default stays one familiar menu command. Extra menu actions are opt-in.
- Never store selections or searches.
- Avoid new permissions. If one is essential, explain why in the pull request and update [PRIVACY.md](PRIVACY.md) in the same change.
- Put text that users see in every `src/_locales/*/messages.json`.

## Translations

Copy `src/_locales/en/messages.json` into a folder named after the [Chrome locale code](https://developer.chrome.com/docs/extensions/reference/api/i18n#locales). Translate each `message`, and keep the Text to Tube name and the `%s` placeholders. Then add the new file to the list in `integration/archive.js` and extend the locale tests in `test/extension.test.js`.
