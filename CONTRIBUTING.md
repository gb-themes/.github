# Contributing

Thank you for helping. Every gb theme follows the same rules.

## Questions, bugs and ideas

Open an issue in the theme's repository (for example [gb-themes/ion](https://github.com/gb-themes/ion/issues)). For a bug, say which page, which browser, light or dark mode, and what you expected to see. A screenshot helps.

## Pull requests

Pull requests are welcome. Each theme is developed in a shared source, together with the files every theme reuses, and each release is published to the theme's repository from there. So a pull request is not merged directly: the maintainer carries the change over into the source, credits you in the commit, and closes the pull request with a link to the release that includes it.

Before you start on something large, open an issue first, so we can agree on the approach.

What makes a change easy to take:

- Edit the sources in `src/pages/` and `src/partials/`, then run `node src/build.mjs` so the built pages match.
- Keep it small and focused on one thing.
- Check it in light and dark mode, on a narrow screen, and with the keyboard.
- Keep text readable: WCAG AA contrast for every colour pair.
- Keep motion behind `prefers-reduced-motion: no-preference`.

## Licence

By contributing, you agree that your contribution is released under the theme's MIT licence.
