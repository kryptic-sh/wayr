# Backlog

## Scope PR CI runs to the jobs a change needs (asked by the owner, 2026-11-28)

A pull request runs every CI job, whatever files it touches. Run only the jobs
whose inputs changed, judged from the PR's changed files. Not started.

- **What exists:** pull requests run `ci.yml` in full; no workflow filters by
  path.
- **How, without a new dependency:** a first job lists the PR's changed files
  against its base (`git diff --name-only`) and maps them to the jobs that need
  them, and the other jobs read its outputs in their `if:`. Changes to
  `.github/`, the lockfile or the toolchain pin select everything; in a Cargo
  workspace a changed crate selects its reverse dependencies too. A path-filter
  action such as `dorny/paths-filter` would be a new dependency, which is the
  owner's call.
- **Keep:** pushes to the default branch, tags and scheduled runs still run
  everything. A skipped job says why in the run summary rather than passing
  silently, and since a job skipped by `if:` reports as skipped, required checks
  and any release job's `needs` must tolerate it; `ci-result` is that summary
  job and now exists; make it the required check once it is green.

## CI

- **The release through the shared actions has not run yet.** (2026-12-14.)
  `.github/workflows/ci.yml` now releases through `github-release` and
  `crates-publish` (pinned `v0.6.1`), with `preflight`, `rehearse-release`,
  `ci-result` and `tag-release-status`. Only the next `v*` tag proves it: check
  every job of that run and that the GitHub Release has the changelog's notes
  and the version is on crates.io. Not exercised before then: the
  `github-release` job (its dry run in `preflight` and `rehearse-release` is),
  the `publish-crates` job and its crates.io confirm step.
- **Move `CARGO_REGISTRY_TOKEN` into the `release` environment.** The `release`
  environment was created on 2026-12-14, restricted to `v*` tags, but the token
  is still an org secret. The owner sets it as an environment secret
  (`gh secret set CARGO_REGISTRY_TOKEN --env release -R kryptic-sh/wayr`) and
  then removes the org secret's access for this repo. `publish-crates` is the
  only job in `environment: release`.
- **No `cargo-machete` job.** Not added with the migration, because it would go
  red today: `calloop-wayland-source` is in `[dependencies]` but nothing in
  `src/` uses it (no `calloop_wayland_source` or `WaylandSource`). Cargo itself
  warns about it too ("unused dependency"), which is why `lint`, `test` and
  `e2e` pass `build-warnings: ''` to `rust-setup`. Remove the dependency: then
  those jobs can go back to the default `deny` and the machete job can be added.
  If it is kept on purpose, ignore it in machete's config instead; the opt-out
  stays.
