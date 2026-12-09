# Proposal

## Why

`charts/technitium` was imported unmodified (#9) and cannot be installed from this repository: it is not
released, its tests do not run in CI, it is excluded from the format check and it has no usable README.

## What Changes

- Move the unit tests to `templates/tests/` so `make test` and CI run them, and keep them out of the package.
- Format the templates with helmfmt, without changing rendered output, and remove the Makefile exception.
- Write the chart README (install, configuration, provenance), with a clear warning about clustering.
- Ship the upstream MIT licence with the chart.
- Replace the dead `home` URL in `Chart.yaml`.
- Add the chart to release-please and to the root README chart table, so it gets published.

Out of scope: fixing the clustering security problem (TLS verification disabled and possible plain-HTTP
login in `templates/job-cluster.yaml`). It needs its own change. Clustering stays available and is off by
default; publishing with a warning is the Product Owner's decision.

No **BREAKING** changes: the chart has never been published from this repository.

## Capabilities

### New Capabilities
- `technitium-distribution`: What users get from the published Technitium chart: where it comes from, its
  licence, its documentation and the warnings they are given.

### Modified Capabilities

None.

## Impact

- `charts/technitium/` (tests, templates formatting, README, LICENSE, `.helmignore`, `Chart.yaml` `home`).
- `Makefile` (`format`), `release-please-config.json`, `.release-please-manifest.json`, root `README.md`.
- Merging makes release-please open a release PR for `technitium`; merging that publishes it.
