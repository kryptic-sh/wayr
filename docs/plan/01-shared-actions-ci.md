# 01 — CI and release on the shared actions

wayr's `.github/workflows/ci.yml` runs on the `kryptic-sh/actions` composite
actions, pinned by commit, with a version comment, which Dependabot's
`github-actions` ecosystem bumps. The org's migration plan is
`docs/plan/06-migration.md` in that repository.

## Scope

- Checks: `lint` (fmt and clippy), `test`, `e2e` under a headless sway, `deny`,
  `audit` and `machete`. Setup is `rust-setup`, which follows
  `rust-toolchain.toml`.
- Release, on a `v*` tag only: `preflight` (tag against the manifest version, a
  `github-release` dry run), `github-release`, then `publish-crates` in
  `environment: release`, which confirms the version on crates.io.
- `rehearse-release` on every push to `main` or a `v*` tag and every manual run:
  both publish actions in dry-run mode, no secret and no environment.
- `ci-result` and `tag-release-status` give the two verdicts.

## Done when

A tag has gone out through these jobs and every one of them passed; the backlog
entries about the `release` environment's secret are then closed and this phase
is marked done.
