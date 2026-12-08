# Technitium PR #9 ready to merge

Product Owner: merge the chart as-is, no release until fixed up, and put the format exception on the same branch (chart files stay identical to source). Added 834db2d: `make format` skips `charts/technitium/`. `GATES_EXIT:0`; `lint-test` and `conventional-title` pass on #9. Merge not yet done.

Follow-up change for technitium (not started): TLS verification / HTTP login in `templates/job-cluster.yaml`; format and remove the Makefile exception; move `tests/` to `templates/tests/` (37 tests pass directly but CI skips them); add to release-please config and manifest; README provenance and upstream licence unconfirmed.

## Next

- Product Owner merges #9.
- Then 6.3 (a real `fix(<chart>)` PR chosen by the Product Owner) and 6.4 (offered, no answer yet).
- Devlog notes dated 20261208 and the 6.1/6.2 ticks are uncommitted.
