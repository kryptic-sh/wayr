# Backlog

## CI

- **The release through the shared actions has not run yet.** (2026-12-14.)
  `.github/workflows/ci.yml` now releases through `github-release` and
  `crates-publish` (pinned by commit), with `preflight`, `rehearse-release`,
  `ci-result` and `tag-release-status`. Only the next `v*` tag proves it: check
  every job of that run and that the GitHub Release has the changelog's notes
  and the version is on crates.io. Not exercised before then: the
  `github-release` job (its dry run in `preflight` and `rehearse-release` is),
  the `publish-crates` job and its crates.io confirm step.

## Considered and declined

- **Further CI work** (scoping PR runs to the jobs a change needs, moving
  `CARGO_REGISTRY_TOKEN` into the `release` environment, dropping
  `build-warnings: ''`): declined because wayr was retired on 2026-12-22 and the
  repository is archived after 0.2.2.
