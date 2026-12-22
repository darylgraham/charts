# Tasks

## 1. Tests and formatting

- [x] 1.1 Move `charts/technitium/tests/` to `templates/tests/` and add `tests` to `.helmignore`; verify `make test` runs the 37 technitium tests (`TEST_EXIT:0`) and `helm package` output holds no suite and renders with `helm template`
- [x] 1.2 Format the six templates with helmfmt and remove the technitium exception and its comment from the `format` target; verify `FORMAT_EXIT:0` and an empty diff of `helm template` output before and after for defaults, Ingress, cluster primary, cluster secondary and zone bootstrap

## 2. Documentation and licence

- [x] 2.1 Add `charts/technitium/LICENSE` from the template headers; verify it is in the packaged chart
- [x] 2.2 Write the chart `README.md` (provenance, install, admin password, configuration, clustering warning ahead of clustering instructions) and set `Chart.yaml` `home`; verify every top-level `values.yaml` key is covered, each YAML snippet renders, and `LINT_EXIT:0`

## 3. Release registration

- [x] 3.1 Add `charts/technitium` to `release-please-config.json` and `.release-please-manifest.json` (`0.6.1`) and a row to the root `README.md` chart table; verify both files parse with `jq`, the link resolves and `GATES_EXIT:0`

## 4. Verification

- [x] 4.1 Human check on a real cluster, before merge: `helm diff upgrade` of this chart against the user's Flux-deployed release of the original chart shows only Flux-managed differences (accepted in place of a fresh test install)

## 5. Review fixes: README accuracy

- [x] 5.1 Correct the uninstall advice: `persistence.existingClaim` must name a claim the release did not create (naming the chart's own claim on upgrade deletes it), and a reinstall on kept data also needs the old password (`config.existingSecret`); verify the README says both
- [x] 5.2 State that a release name containing `technitium` gives `<release>-...` resource names; verify against `helm template` for `technitium-primary`
- [x] 5.3 Warn that with `bootstrap` zones set, a password changed in the web console must also be put in the admin Secret or the pod stops being Ready; verify against `files/bootstrap.sh` and `LINT_EXIT:0`

## Workflow follow-up

- Open the PR as `feat(technitium): ...`; check the release PR proposes `0.6.2` before merging it.
- Plan the clustering security fix as a separate change; include the manual-join `NOTES.txt` bug (wrong Service name when the primary release name contains `technitium`, and an IP URL the join Job says is rejected).
- Archive this change after the first release is published.
