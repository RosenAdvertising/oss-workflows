# oss-workflows

Reusable GitHub Actions workflows (CI + release) shared by Rosen Advertising's public repositories.

- `ci.yml` — secrets scan (gitleaks, blocking), pre-commit checks, per-language test/lint jobs. Call with `uses: RosenAdvertising/oss-workflows/.github/workflows/ci.yml@v1`.
- `release.yml` — release-please (Conventional Commits → Release PR → tagged GitHub Release) plus per-profile release assets. Call with `uses: RosenAdvertising/oss-workflows/.github/workflows/release.yml@v1`.

`v1` is a rolling tag: callers pin `@v1` and pick up fixes when the tag moves. Breaking changes get a new major tag.

## License

MIT

## v4.2 (one job)

From v4.2 this host runs every check as one job named `ci`, so a caller has one required check, `ci / ci`. It is the
same workflow as the fleet's private hosts, with every action pinned to a commit SHA. Call it with a SHA pin:

```yaml
jobs:
  ci:
    uses: RosenAdvertising/oss-workflows/.github/workflows/ci.yml@<v4.2 commit sha> # v4.2
```

Public callers run on GitHub-hosted runners. Pull requests from forks always run on `ubuntu-latest`.
