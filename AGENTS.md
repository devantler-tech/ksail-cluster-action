# ksail-cluster-action

This repository publishes the KSail Cluster GitHub Action. The shared engineering contract is
[devantler-tech/monorepo AGENTS.md](https://github.com/devantler-tech/monorepo/blob/main/AGENTS.md).

## Maintenance

- `action.yml` only calls `.github/actions/ksail-cluster` in
  [devantler-tech/ksail](https://github.com/devantler-tech/ksail). Fix a problem with a cluster there, so there is
  one copy of the code. Pin that call to the commit of a KSail release.
- Keep the inputs and their defaults the same as in KSail, and keep them backward compatible. A breaking change
  needs a breaking Conventional Commit title.
- CI creates a real Vanilla cluster and a real Talos cluster and opens an app in each. Both must pass before a merge.
- `.github/workflows/release.yaml` makes the release after a merge. Listing it on the GitHub Marketplace is a
  separate step by a maintainer.
