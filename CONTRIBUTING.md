# Contributing

Thanks for helping. Every winplaybox-npm repository follows the same layout and workflow, so the steps below apply everywhere.

## Before you start

- For bugs, open an issue with a minimal reproduction.
- For new features or behaviour changes, open an issue first so the design can be agreed before you write code.
- For security problems, follow [SECURITY.md](SECURITY.md) instead of opening an issue.

## Repository layout

| Path | Purpose |
| --- | --- |
| `src/` (or the language's standard source dir) | Library code |
| `tests/` or `test/` | Unit and integration tests |
| `README.md` | Usage, API and limitations |
| `CHANGELOG.md` | One entry per release ([Keep a Changelog](https://keepachangelog.com/)) |
| `.github/workflows/ci.yml` | Lint, type-check, test and package checks on every push and PR |
| `.github/workflows/publish.yml` | Release to the registry through trusted publishing |
| `.github/dependabot.yml` | Weekly dependency and GitHub Actions updates |

## Making a change

1. Fork the repository and create a branch from `main`.
2. Add or update tests for every behaviour change.
3. Run the same checks CI runs. The README of each repo lists the exact commands, for example `npm test`, `pytest`, `go test ./...`, `cargo test`, `composer test` or `./gradlew check`.
4. Add a line under `## Unreleased` in `CHANGELOG.md`.
5. Open a pull request and fill in the template.

## Pull request rules

- Keep PRs focused on one change.
- CI must be green before merge.
- Public API changes need README updates.
- Packages should stay free of runtime dependencies unless there is a strong reason.

## Releases

Maintainers create a GitHub release. The `publish.yml` workflow then builds and publishes the package. Nobody publishes from a laptop.

## Licence

By contributing you agree that your contribution is licensed under the repository's MIT licence.
