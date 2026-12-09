# Helm Charts

A collection of Helm charts for deploying applications on Kubernetes.

## Usage

Add this repository to Helm:

```bash
helm repo add darylgraham https://darylgraham.github.io/charts
helm repo update
```

## Charts

| Chart | Description |
|-------|-------------|
| [home-information](charts/home-information/README.md) | Helm chart for deploying Home Information on Kubernetes |
| [outline](charts/outline/README.md) | Helm chart for deploying Outline, a team knowledge base (a fork of the lrstanley chart) |
| [prometheus-pve-exporter](charts/prometheus-pve-exporter/README.md) | Helm chart for deploying prometheus-pve-exporter, a Prometheus exporter for Proxmox VE |
| [technitium](charts/technitium/README.md) | Helm chart for deploying Technitium DNS Server (restored from the Bugs5382 chart) |

List the published versions with `helm search repo darylgraham` (add `--devel` to include release candidates).

## Development

### Prerequisites

- [Helm](https://helm.sh/docs/intro/install/) v3+
- [helm-unittest](https://github.com/helm-unittest/helm-unittest) plugin

### Setup

Install the required Helm plugins:

```bash
make init
```

### Running Tests

```bash
make test
```

## Releasing

Versions are decided by the pipeline from [Conventional Commits](https://www.conventionalcommits.org/); never edit a chart's `version:` or `CHANGELOG.md` by hand.

1. Open a PR whose **title** is a Conventional Commit, e.g. `fix(prometheus-pve-exporter): quote the target label`. PRs are squash-merged, so the title becomes the commit message (the `PR title` check enforces it).
2. After the merge, release-please opens (or updates) a release PR per chart, `chore(main): release <chart> <version>`, with the bumped `Chart.yaml` and a generated changelog entry.
3. Merge the release PR to publish: it creates the `<chart>-<version>` tag and GitHub release, attaches the package and updates the Helm index.

| Commit | Release |
|--------|---------|
| `fix:`, `perf:` | patch |
| `feat:` | minor (patch while a chart is below 1.0) |
| `feat!:` or a `BREAKING CHANGE:` footer | major (minor while a chart is below 1.0) |
| `docs:`, `ci:`, `chore:`, `test:`, `refactor:`, `style:`, `build:` | no release |

Mark a change as breaking if it renames or removes a `values.yaml` key, changes a selector or immutable field, or otherwise needs action from existing users.

**Adding a chart.** Add a package for `charts/<name>` to `release-please-config.json` (`"release-type": "helm"`, `"component": "<name>"`, plus `bump-minor-pre-major` and `bump-patch-for-minor-pre-major` below 1.0) and its `Chart.yaml` version to `.release-please-manifest.json`. A chart missing from these never releases, and nothing warns you. Check the version on its first release PR before merging.

**Repository settings.** Releasing depends on these, which are not stored in the repo:

- Settings -> Actions -> General allows GitHub Actions to create pull requests.
- The Actions allow-list there permits the third-party actions in `.github/workflows/`, including `googleapis/release-please-action@*` and `amannn/action-semantic-pull-request@*`. A blocked action shows as `startup_failure`.
- Pull requests are squash-merged only, with the PR title as the commit title and a blank message.

**Release candidates.** A chart can publish `X.Y.Z-rc.N` versions by setting `"versioning": "prerelease"`, `"prerelease": true` and `"prerelease-type": "rc.0"` for its package in `release-please-config.json`; set `"prerelease": false` to graduate to `X.Y.Z`. Install one with `helm install --devel` or an exact `--version`.
