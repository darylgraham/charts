# Tasks

## 1. Spike (skipped)

The Product Owner chose not to run the spike (the dry run needed running the npm package with a GitHub token and a throwaway branch). The unverified details move to the live run in section 6; see `design.md` Risks. No tasks.

## 2. release-please config and CHANGELOG adoption

- [x] 2.1 Add `release-please-config.json` (three packages, `helm` type, tag settings from design decisions 2 and 5, no prerelease) and `.release-please-manifest.json` seeded with 0.1.2, 1.10.0, 0.1.0; verify both parse as JSON, the config validates against release-please's published JSON schema (`schemas/config.json` in the release-please repo), and every package path exists with a `Chart.yaml`
- [x] 2.2 Normalise `charts/home-information/CHANGELOG.md` and `charts/prometheus-pve-exporter/CHANGELOG.md` (remove the stale `## [Unreleased]` heading so generated entries sit under the title; keep all history); verify `git diff` shows only that removal

## 3. Release workflow

- [x] 3.1 Rewrite `.github/workflows/release-charts.yml`: job `release-please` (SHA-pinned action, outputs `releases_created`, `paths_released`, permissions `contents: write`, `pull-requests: write`) and job `publish` (`needs`, `if: releases_created`, `contents: write`) that sets up the pinned Helm, runs `make chart-deps`, then packages, uploads and indexes only the released charts using `cr package`, `cr upload --replace-existing` and `cr index --push --replace-existing` (design decision 3), with `chart-releaser-action` `install_only` to get `cr` and Git credentials/identity configured for the `gh-pages` push; remove the CHANGELOG-sync step; keep the `release` concurrency group and timeouts. Verify the file parses, every `uses:` is a 40-char SHA with a tag comment, and the old sync/push step is gone (`grep -n 'git push' .github/workflows/release-charts.yml` is empty)

## 4. Conventional-title enforcement

- [x] 4.1 Add `.github/workflows/pr-title.yml` (`pull_request` events `opened edited synchronize reopened`, `permissions: pull-requests: read`, SHA-pinned `amannn/action-semantic-pull-request`, allowed types from design decision 7); verify the file parses, has no `pull_request_target`, and pins the action to a 40-char SHA (that the PR for this change passes it is checked in 6.2)
- [x] 4.2 Set `commit-message: { prefix: ci }` for the `github-actions` ecosystem in `.github/dependabot.yml` and verify it parses and the prefix key is present

## 5. Documentation

- [x] 5.1 Update `CLAUDE.md`: replace the "CHANGELOG owns the version" decision with the release-please flow (never hand-edit `version:` or CHANGELOGs; release by merging the release PR), record the squash-merge and PR-title rule, how to mark a breaking change (`feat!:` / `BREAKING CHANGE:`, including values renames and selector changes), and the rc channel procedure; verify `grep -n 'Unreleased' CLAUDE.md` finds no remaining instruction to edit `[Unreleased]`
- [x] 5.2 Add a short "Releasing" section to the root `README.md` (commit types -> bump, release PR, rc channel, `helm search repo --devel`) and verify the documented commands against the release-please and chart-releaser docs/CLI help

## 6. Prove it on GitHub

- [x] 6.1 **Needs human confirmation.** Product Owner (a) restricts the `protect-main` ruleset's allowed merge methods to squash only (Settings -> Rules) and (b) sets the repo's squash-merge default to "Pull request title" with a blank message body (Settings -> General -> Pull Requests; otherwise a single-commit PR is squashed with its commit message, not the checked title, and GitHub's default body lists every branch commit as `* feat(...): ...` lines that release-please may count as releasable commits for any chart whose files the PR touched). Verify (a) with `gh api repos/darylgraham/charts/rulesets/17866777 --jq '.rules[]|select(.type=="pull_request").parameters.allowed_merge_methods'` returning only `squash`, and (b) with `gh api repos/darylgraham/charts --jq '[.squash_merge_commit_title,.squash_merge_commit_message]'` returning `["PR_TITLE","BLANK"]`
- [x] 6.2 Open the PR for this change (title `ci: automate chart releases with release-please`), verify `CI` and `PR title` are green (this is the check that the PR passes the title workflow from 4.1), merge it after the Product Owner's confirmation, then verify the `Release Charts` run on `main` succeeds, creates no release (a `ci:` change), and that no release PR is opened
- [x] 6.3 **Needs human confirmation.** With a real `fix(<chart>): ...` PR chosen by the Product Owner, verify the release PR appears with the expected patch version and a generated CHANGELOG entry in the right place (this is the first check of the CHANGELOG normalisation, 2.2); after the Product Owner merges the release PR verify the tag, the GitHub release with its `.tgz` asset (the first live check of `cr upload --replace-existing`), the `gh-pages` index (`helm repo update && helm search repo darylgraham`) and a re-run of the workflow succeeding without changes
- [x] 6.4 Verify a bad PR title is rejected (open a draft PR titled `update stuff`, confirm `PR title` fails, then close it)

## 7. Review fixes: release docs

- [x] 7.1 `CLAUDE.md` and `README.md`: a new chart must be added to `release-please-config.json` and `.release-please-manifest.json`, or it never releases
- [x] 7.2 `README.md`: record the repo settings releasing depends on (Actions allow-list, Actions allowed to create PRs); `CLAUDE.md` points to it
- [x] 7.3 `CLAUDE.md`: release PR runs are held for approval (optional), rather than "CI does not run"

## Workflow follow-up

- Archive the change once 6.1-6.4 are confirmed.
- A real release candidate is not published as part of this change; the first use of the rc channel follows the documented procedure.
