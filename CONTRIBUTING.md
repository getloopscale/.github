# Contributing

Thanks for helping. This guide applies to every repository in the `getloopscale` organization that does not carry its own `CONTRIBUTING.md`.

## Before you start

- For a bug, open an issue with the version, the steps to reproduce it, what you expected and what happened.
- For a feature or a larger change, open an issue first so we can agree on the approach before you write the code.

## Pull requests

1. Fork the repository and branch from `workspace`.
2. Keep each pull request to one change, with a test that fails without it.
3. Run the repository's checks locally (`pnpm install`, `pnpm build`, `pnpm test` and the lint script in its `package.json`).
4. If the change is visible to people who install the package, add a changeset with `pnpm changeset` and an entry under `## [Unreleased]` in `CHANGELOG.md`.
5. Open the pull request against `workspace` and say what it fixes and how you tested it.

Commits, comments and documentation are written in English.

## Conduct and security

Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md). Report a vulnerability privately, as described in the [security policy](SECURITY.md).
