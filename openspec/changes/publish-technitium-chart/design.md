# Design

## Context

See proposal.md. The chart's 37 tests pass from `tests/`. `helmfmt --check` reports six unformatted
templates. Unlike the other charts, its `.helmignore` does not exclude `tests`. No `technitium-*` tag or
release exists; `Chart.yaml` is at `0.6.1`. The template headers carry the MIT licence.

## Goals / Non-Goals

**Goals:** bring the chart to the same gates and release path as the others, with rendered output
unchanged.

**Non-Goals:** any behaviour change, including the clustering security fix; reworking `ci/` values files;
new tests beyond what already exists.

This change also touches the `Makefile`, release config and root README, which is needed to release a
chart.

## Decisions

- **Add `tests` to `.helmignore` in the same commit as the move.** Without it Helm renders the suites
  under `templates/tests/` as manifests.
- **Prove formatting is behaviour-neutral by diffing renders** before and after, for defaults, Ingress,
  cluster primary, cluster secondary and zone bootstrap, with a fixed admin password. `job-cluster.yaml`
  embeds a shell script, so whitespace matters. A reviewed formatter diff alone would not be enough.
- **Manifest starts at `0.6.1`; the first release is the next version (`0.6.2`).** Pre-1.0 bump flags
  match the other pre-1.0 charts. Not republishing `0.6.1` avoids reusing a version upstream may have
  shipped with different content. `Chart.yaml` `version` is not hand-edited.
- **Keep the upstream maintainer in `Chart.yaml`**, as the `outline` fork does. Only the dead `home` URL
  changes, to `https://technitium.com/dns/`.
- **Licence as `charts/technitium/LICENSE`**, copied from the headers; headers stay.
- **Warning lives in the README only.** No render-time block, per the Product Owner.

## Risks / Trade-offs

- [Published chart with a known clustering weakness] -> Off by default, warned in the README, follow-up
  change.
- [The chart has never been installed from this repository] -> Human install check before merge.
- [release-please proposes an unexpected version] -> Check the release PR before merging it.
