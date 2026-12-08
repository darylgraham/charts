# Stopped: PR title workflow fails at startup

<!-- Section: 6 · Tasks: 6.1–6.2 · Base: 9193969 -->

Product Owner approved pushing and opening PRs. PR #8 (`ci: automate chart releases with release-please`, head 9193969, 8 commits): `CI` passes; `PR title` run 47948104572 is `startup_failure` (no jobs). The pin matches tag v6.1.3 and the YAML reads as valid. Unverified hypothesis: the repo's Actions allow-list blocks `amannn/action-semantic-pull-request` (and maybe `googleapis/release-please-action`); the token gets 403 on the actions permissions API.

6.1 not done at last check: ruleset allows squash+rebase; squash default is COMMIT_OR_PR_TITLE / COMMIT_MESSAGES. The ruleset also requires 1 approval.

At the Product Owner's request the Technitium chart went, unmodified, to `feat/add-technitium-chart` -> PR #9. Its CI fails on `FORMAT_EXIT:1` (6 templates); lint, test, validate passed locally. Security findings in `job-cluster.yaml` (curl -k, ignoreCertificateErrors, HTTP login) are deferred to a separate change. #9 must not merge before #8: main's current workflow would publish technitium 0.6.1.

Gotcha: `git push` has no stored credential here; used `git -c credential.helper= -c credential.helper='!gh auth git-credential' push`. Don't pipe a push without `pipefail`: a failed push was masked and #8 was briefly opened from a stale remote branch.

## Next

- Waiting on the Product Owner: the error shown at https://github.com/darylgraham/charts/actions/runs/47948104572 (and Settings -> Actions -> General -> allowed actions). Fix, then confirm `PR title` passes on #8 before any merge.
- Then 6.1 settings, 6.2 merge of #8, 6.3, 6.4.
- This note is uncommitted.
